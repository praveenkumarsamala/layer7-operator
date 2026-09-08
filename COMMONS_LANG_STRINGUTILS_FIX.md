# Fix: `org/apache/commons/lang/StringUtils` NoClassDefFoundError on Portal-published APIs

## Who this is for

You're following the [example/portal-integration](example/portal-integration/readme.md) quickstart
(Layer7 Operator + Developer Portal + Gateway), you've completed every documented step, but calling
a Portal-published API returns a SOAP fault instead of the expected `Invalid API Key` response.

If you're in a fresh environment hitting the same symptom, read the "Quick diagnosis" section first
to confirm you're looking at the same bug, then jump to "The fix" to apply the workaround.

## Symptom

Calling a Portal-published API (e.g. the Shipping API from the quickstart) returns:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/">
    <soapenv:Body>
        <soapenv:Fault>
            <faultcode>soapenv:Server</faultcode>
            <faultstring>Error in assertion processing</faultstring>
            <faultactor>https://gateway.brcmlabs.com/api/v1/shipping</faultactor>
            <detail>
                <l7:policyResult
                    status="org/apache/commons/lang/StringUtils" xmlns:l7="http://www.layer7tech.com/ws/policy/fault"/>
            </detail>
        </soapenv:Fault>
    </soapenv:Body>
</soapenv:Envelope>
```

Instead of the documented/expected response for an unauthenticated call:

```
Invalid API Key
```

The Gateway pod's own logs show the same failure per-request:

```
SEVERE  com.l7tech.server.SoapMessageProcessingServlet: {"service":"Shipping API [/api/v1/shipping]", ...,
"message":"org/apache/commons/lang/StringUtils", ...}
```

## Quick diagnosis (confirm you have this exact bug before applying the fix)

1. Confirm the request is actually reaching the Gateway and resolving to the service (not a
   routing/network problem). If you instead see `Request URL not resolved` in the Gateway logs,
   your problem is different — the API isn't deployed to this pod at all (see "Related gotcha:
   the `L7Api` stale-pod problem" below).
2. Exec into the Gateway pod and confirm there is no `commons-lang` (2.x) jar anywhere, only
   `commons-lang3`:
   ```
   kubectl exec <portal-ssg-pod> -- find / -iname "commons-lang*.jar" 2>/dev/null
   kubectl exec <portal-ssg-pod> -- ls /opt/SecureSpan/Gateway/runtime/lib | grep -i commons
   ```
   Expected output before the fix: only `commons-lang3-*.jar`, nothing named `commons-lang-*.jar`.
3. Check the Gateway startup logs for a `ModulesScanner` conflict between two versions of the same
   assertion module:
   ```
   kubectl logs <portal-ssg-pod> | grep -i ModulesScanner
   ```
   You should see something like:
   ```
   INFO  ... Checking module with updated timestamp: ApiPortalIntegrationAssertion-11.1.2.20324.aar
   INFO  ... Registering dynamic assertion ... from newly-registered module ApiPortalIntegrationAssertion-11.1.2.20324.aar ...
   INFO  ... Checking module with updated timestamp: ApiPortalIntegrationAssertion-11.2.1.26672.aar
   SEVERE ... Unable to load assertion module [ApiPortalIntegrationAssertion-11.2.1.26672.aar] (ignoring it until it changes):
          Unable to instantiate modular assertion: Declared assertion class is duplicate of assertion from another module:
          com.l7tech.external.assertions.authandmgmtserviceinstaller.ApiPortalAuthAndMgmtServiceInstallerAssertion
   ```
4. Confirm both `.aar` files physically exist side by side in the assertions folder:
   ```
   kubectl exec <portal-ssg-pod> -- ls -la /opt/SecureSpan/Gateway/runtime/modules/assertions/ | grep -i portal
   ```
   Expected:
   ```
   -rw-r--r-- 1 gateway_runner gateway  2209870 ... ApiPortalIntegrationAssertion-11.1.2.20324.aar
   -rwxr-xr-x 1 root           root     2334070 ... ApiPortalIntegrationAssertion-11.2.1.26672.aar
   ```

If all four of the above match, you have this bug and the fix below will resolve it.

## Root cause

This is a **packaging defect in the `caapim/gateway-init-portal` container image**, not a bug in
the layer7-operator itself, and not something fixable purely by changing example YAML version
numbers (we tried — see "What we ruled out" below).

`gateway-init-portal` is an init container (declared in the `Gateway` CR under
`spec.app.initContainers`) whose job is to drop Portal-integration assertion modules into the
Gateway's `runtime/modules/assertions` directory before the Gateway process starts (via the
Gateway image's own `/opt/docker/rc.d/003-parse-custom-files.sh` bootstrap script, which copies
staged files from `/opt/docker/custom/*` subfolders to their final locations — see
"Reference: the `/opt/docker/custom` staging mechanism" below for the full mapping).

The specific module it drops — `ApiPortalIntegrationAssertion-11.1.2.20324.aar` — is a **legacy
build** (note the `11.1.2` version in the filename; it predates Gateway 11.2.x) that depends on
Apache **Commons Lang 2.x** (`org.apache.commons.lang.StringUtils`). This has been true of *every*
published tag of `gateway-init-portal` we checked (`5.4.2` and `5.4.2.3`, the latest available on
Docker Hub as of this writing) — the legacy `.aar` is unchanged between them.

Modern Gateway images (11.2.x) only bundle **Commons Lang 3** (`commons-lang3-3.17.0.jar`) on the
main classpath — `commons-lang` (2.x) was dropped. So the moment policy execution invokes a class
from that legacy assertion module that calls `org.apache.commons.lang.StringUtils`, you get
`NoClassDefFoundError`, surfaced by the Gateway as the SOAP fault shown above.

There's a second, compounding wrinkle specific to Gateway `11.2.1`: that Gateway image *also*
ships its own newer, built-in copy of the same assertion
(`ApiPortalIntegrationAssertion-11.2.1.26672.aar`, dated to the image's own build). At startup,
the Gateway's `ModulesScanner` loads modules in a fixed order; the legacy one (delivered by the init
container) gets scanned and registers its classes *first*, so when the newer built-in one tries to
register the same class name
(`com.l7tech.external.assertions.authandmgmtserviceinstaller.ApiPortalAuthAndMgmtServiceInstallerAssertion`),
it's rejected as a duplicate and never loads. The old, broken module wins the race every time,
regardless of which combination of Gateway version and `gateway-init-portal` version you use — the
`StringUtils` failure reproduces on both Gateway `11.2.0` and `11.2.1`.

## What we ruled out

Before landing on the fix below, we tried (and rejected) these paths — recorded here so a future
session doesn't waste time re-treading them:

- **Bumping `gateway-init-portal` from `5.4.2` → `5.4.2.3`**: no effect. Confirmed via Docker Hub
  (`https://hub.docker.com/v2/repositories/caapim/gateway-init-portal/tags`) that `5.4.2.3` is the
  newest tag available, and it ships the exact same broken `ApiPortalIntegrationAssertion-11.1.2.20324.aar`.
- **Bumping the Gateway from `11.2.0` → `11.2.1`**: no effect on the `StringUtils` error itself
  (though it did surface the secondary duplicate-module conflict described above). The readme
  documents `11.2.1` as the tested version, so this bump is still worth keeping, but it does not
  fix this bug on its own.
- **Bumping `portal-bulk-sync` / `portal-g2c-agent`**: not applicable — Docker Hub only has a
  `5.4.2` tag for either image, nothing newer exists to try.

## The fix

Since neither the Gateway nor Portal container images ship a `commons-lang` (2.x) jar anywhere,
the fix is to add one ourselves, using the Gateway's own supported "external libraries" staging
mechanism (`/opt/docker/custom/external-libraries/*.jar` → copied to
`/opt/SecureSpan/Gateway/runtime/lib/ext/` by the Gateway image's built-in
`003-parse-custom-files.sh` bootstrap script). `commons-lang-2.6.jar` is the last release of Apache
Commons Lang 2.x (Apache License 2.0, freely redistributable), available from Maven Central.

We deliver it via the Gateway CR's `spec.app.customConfig.mounts` mechanism, which mounts an
existing Kubernetes Secret directly onto the **main gateway container** (no extra init container
needed — see "Why not an init container" below for why that's important).

### 1. Create the Secret containing the jar

```bash
curl -fsSL -o /tmp/commons-lang-2.6.jar \
  https://repo1.maven.org/maven2/commons-lang/commons-lang/2.6/commons-lang-2.6.jar

kubectl create secret generic commons-lang-jar \
  --from-file=commons-lang-2.6.jar=/tmp/commons-lang-2.6.jar \
  -n <namespace>
```

(In this repo, `make commons-lang-fix` in [example/Makefile](example/Makefile) does this for you,
and `make portal-example` now depends on it automatically.)

### 2. Add `customConfig` to the Gateway CR

```yaml
spec:
  app:
    customConfig:
      enabled: true
      mounts:
      - name: commons-lang-jar
        mountPath: /opt/docker/custom/external-libraries/commons-lang-2.6.jar
        subPath: commons-lang-2.6.jar
        ref:
          name: commons-lang-jar
          type: secret
```

This is already added to [example/gateway/portal-gateway.yaml](example/gateway/portal-gateway.yaml)
in this repo (look for the `customConfig` block, right before the `service:` section under
`spec.app`).

**Important**: `mountPath` must be the *full path including the filename*
(`.../external-libraries/commons-lang-2.6.jar`), and `subPath` must exactly match the key name you
gave the Secret (`commons-lang-2.6.jar`). If `mountPath` is just the directory, Kubernetes will try
to mount the entire Secret as a directory there and it won't land as a single file the way the
bootstrap script expects.

### 3. Apply and roll out

```bash
kubectl apply -f ./gateway/portal-gateway.yaml -n <namespace>
kubectl rollout status deployment portal-ssg -n <namespace>
```

### 4. Re-sync any already-deployed Portal APIs (see gotcha below)

If you had already published an API from the Portal before this fix, its `L7Api` custom resource
will still point at the *old* pod name in its status and won't automatically redeploy to the new
pod. Force a resync by touching an annotation (any metadata change re-triggers the `L7Api`
reconciler):

```bash
kubectl get l7api -n <namespace>
kubectl annotate l7api <l7api-name> force-resync="$(date +%s)" --overwrite -n <namespace>
```

### 5. Verify

```bash
POD=$(kubectl get pods -l app.kubernetes.io/name=portal-ssg -n <namespace> -o jsonpath='{.items[0].metadata.name}')

# jar should now be present in the shared classpath
kubectl exec "$POD" -n <namespace> -- ls -la /opt/SecureSpan/Gateway/runtime/lib/ext/ | grep commons-lang

# should return zero matches
kubectl logs "$POD" -n <namespace> | grep -i StringUtils

# should now return "Invalid API Key" instead of a SOAP fault
curl -sk https://<your-gateway-host>/api/v1/shipping
```

The `ModulesScanner` `SEVERE` duplicate-module message (see Quick diagnosis, step 3) will **still
appear** in the logs after this fix — that's expected and harmless. The fix doesn't resolve the
module conflict itself; it just ensures the module that *does* win the race (the old, legacy one)
has the dependency it needs to actually run correctly.

## Why not an init container?

The first attempt at this fix added a *second* init container (alongside the existing
`gateway-init`) to download the jar into the same `/opt/docker/custom` shared volume. **This
breaks the Deployment.** The layer7-operator's Gateway controller
([pkg/gateway/deployment.go](pkg/gateway/deployment.go), around the `InitContainers` loop) builds
one `corev1.Volume` entry **per volumeMount name found across all initContainers, without
deduplicating by name**. Since both init containers declared a volumeMount named
`config-directory`, the operator generated two `Volume{Name: "config-directory"}` entries in the
pod spec, which the Kubernetes API server rejects outright:

```
Deployment.apps "portal-ssg" is invalid: [
  spec.template.spec.volumes[1].name: Duplicate value: "config-directory",
  spec.template.spec.containers[0].volumeMounts[1].mountPath: Invalid value: "/opt/docker/custom": must be unique
]
```

This is a real, reproducible bug in the operator (missing volume dedup when multiple
`spec.app.initContainers` entries share a volumeMount name) — worth fixing upstream, but the
`customConfig.mounts` approach sidesteps it entirely by not touching `initContainers` at all, so we
used that instead for this workaround.

## Reference: the `/opt/docker/custom` staging mechanism

The Gateway container image includes `/opt/docker/rc.d/003-parse-custom-files.sh`, which runs at
container startup (before the Gateway Java process starts) and copies files from staging
subfolders under `/opt/docker/custom/` to their real destinations:

| Staging subfolder (`/opt/docker/custom/...`) | File type | Copied to |
|---|---|---|
| `custom-assertions/` | `.jar` | `/opt/SecureSpan/Gateway/runtime/modules/lib` |
| `modular-assertions/` | `.aar` | `/opt/SecureSpan/Gateway/runtime/modules/assertions` |
| `external-libraries/` | `.jar` | `/opt/SecureSpan/Gateway/runtime/lib/ext` |
| `custom-properties/` | `.properties` | `/opt/SecureSpan/Gateway/node/default/etc/conf` |
| `bundle/` | `.bundle` / `.json` | `/opt/SecureSpan/Gateway/node/default/etc/bootstrap/bundle` |
| `health-checks/` | `.sh` | `/opt/docker/rc.d/diagnostic/health_check` |
| `scripts/` | `.sh` | executed directly |

`gateway-init-portal` populates `modular-assertions/` (hence why its broken `.aar` lands in
`runtime/modules/assertions`). We used `external-libraries/` (→ `runtime/lib/ext`, a shared
classpath location) for the `commons-lang` fix.

## Related gotcha: the `L7Api` stale-pod problem

Independent of the `StringUtils` bug, we also hit a second, unrelated issue worth documenting
since it looks similar at first glance: after *any* Gateway pod replacement (a rollout, a version
bump, a crash) you may see `Request URL not resolved` for a previously-working Portal API, even
though the `L7Api` resource shows `status.ready: true`.

**Cause**: this Gateway runs with `spec.app.management.database.enabled: false` (no persistent
database — that's the point of the Redis-backed state-store integration this example
demonstrates). Portal-published APIs are pushed to a Gateway pod via a **live Graphman API call**
made directly to that pod's IP by the `L7ApiReconciler`
([pkg/api/reconcile/l7api.go](pkg/api/reconcile/l7api.go)), and the result is tracked **per pod
name** in `L7Api.status.gateways[]`. That reconciler's controller
([internal/controller/api/controller.go](internal/controller/api/controller.go)) only watches the
`L7Api` CR itself — it does not watch `Gateway`/`Pod` objects, and doesn't requeue periodically.
So when the pod is replaced, nothing tells it to re-push the API to the new pod; the API silently
stops existing on the Gateway until something else causes an `L7Api` reconcile.

**Fix**: force a reconcile by touching any annotation on the affected `L7Api` object (same command
as step 4 above):
```bash
kubectl annotate l7api <l7api-name> force-resync="$(date +%s)" --overwrite -n <namespace>
```
Check `status.gateways[]` afterward — it should show a new `DEPLOY`/`SUCCESS` entry for the
*current* pod name.

## Files changed in this repo as part of this fix

- [example/gateway/portal-gateway.yaml](example/gateway/portal-gateway.yaml) — bumped
  `version`/`image` to Gateway `11.2.1` (matching what the readme documents), bumped
  `initContainers[0].image` (`gateway-init`) to `caapim/gateway-init-portal:5.4.2.3`, and added the
  `customConfig` block described above.
- [example/Makefile](example/Makefile) — added a `commons-lang-fix` target that downloads the jar
  and creates the `commons-lang-jar` secret, and added it as a dependency of `portal-example`.

## How to apply this in a brand-new environment

If you're starting from scratch in a new cluster/namespace:

```bash
cd example
make portal-example   # now includes commons-lang-fix automatically
```

If you already have a running environment from before this fix existed:

```bash
cd example
make commons-lang-fix NAMESPACE=<your-namespace>
kubectl apply -f ./gateway/portal-gateway.yaml -n <your-namespace>
kubectl rollout status deployment portal-ssg -n <your-namespace>
# then re-sync any existing L7Api objects as described above
kubectl get l7api -n <your-namespace>
kubectl annotate l7api <l7api-name> force-resync="$(date +%s)" --overwrite -n <your-namespace>
```
