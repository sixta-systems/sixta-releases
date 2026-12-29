# Running SIXTA from a release

This is where SIXTA is distributed. The source repositories are private;
this page, the releases beside it and the two release image packages are
public, and nothing on this page needs a GitHub account. SIXTA is two
container images deployed as one unit, or two RPM packages for a RHEL 9
host, versioned together: one release `vX.Y.Z` here carries both
packages, the public signing key, an SBOM of each binary, a checksum file
per package, the deployment bundle and the digest of each image
(`sixta-backend.image-digest`, `sixta-mcp-tools.image-digest`), which the
two image tags `vX.Y.Z` resolve to.

This is proprietary software, and downloading it grants no licence: use is
under a written agreement with Sixta Systems Inc. The terms are in
`LICENSE.txt` beside this page and in every release, inside each RPM under
`/usr/share/licenses/`, at the root of each image, and printed by either
binary with `--license`. To report a security issue, see `SECURITY.md`.

| Image | What | Port |
|---|---|---|
| `ghcr.io/sixta-systems/sixta-releases/sixta-mcp-tools:vX.Y.Z` | the MCP tools server (database, AWS, Datadog, PMM, ServiceNow reads; governed writes) | 8080, never published |
| `ghcr.io/sixta-systems/sixta-releases/sixta-backend:vX.Y.Z` | investigations, the web UI, the standing analyses | 8100 web, 8091 probes, 8090 notify (never published) |

The two packages hold release tags and nothing else: an image appears there
only once its release was published, and there is no `latest`, so pin a
version, or the digest behind it. Both are `linux/amd64`, run as user
`sixta` (uid 1000), and carry a SLSA provenance attestation and an SPDX SBOM:

    docker buildx imagetools inspect ghcr.io/sixta-systems/sixta-releases/sixta-backend:vX.Y.Z --format '{{.Manifest.Digest}}'   # the release's sixta-backend.image-digest
    docker buildx imagetools inspect ghcr.io/sixta-systems/sixta-releases/sixta-backend:vX.Y.Z --format '{{json .SBOM}}'

Every release is cut in both source repositories on the same day, and
everything in a release here was built from that pair. A rollback is the
previous `vX.Y.Z` on both. Start mcp-tools first, then the backend (the
backend's tool schemas are strict about the server's version). The compose
file and the systemd units order their startup; in a pod both containers
start together, and the backend retries each MCP URL for two minutes and
re-establishes its session when the server restarts, so the rule matters
only when you start the two by hand.

## Pulling the images

The images are public, so no login is needed:

    docker pull ghcr.io/sixta-systems/sixta-releases/sixta-backend:vX.Y.Z
    docker pull ghcr.io/sixta-systems/sixta-releases/sixta-mcp-tools:vX.Y.Z

If runtime pulls from an external registry are blocked on your network,
import once into your own registry and run from there:

    az acr import --name <yourregistry> \
      --source ghcr.io/sixta-systems/sixta-releases/sixta-backend:vX.Y.Z \
      --image sixta-backend:vX.Y.Z

and the same for `sixta-mcp-tools`. The attestation manifests travel with the
image (they appear as `unknown/unknown` platform entries in an index listing;
that is expected).

## The deployment bundle

Each release carries `sixta-deploy-vX.Y.Z.tar.gz`: this page with
`LICENSE.txt` and `SECURITY.md` beside it, the compose file, the pod
spec, the two environment templates and the smoke script, which the next
two sections use. The two files that name a version,
`.env.example`'s `SIXTA_VERSION` and the pod spec's `image:` lines, are
stamped with the release's tag when the bundle is built, so the bundle
from `vX.Y.Z` runs `vX.Y.Z` as it stands. Download it from the release
page, or:

    gh release download vX.Y.Z -R sixta-systems/sixta-releases -p 'sixta-deploy-*'
    tar xzf sixta-deploy-vX.Y.Z.tar.gz

(`curl -LO https://github.com/sixta-systems/sixta-releases/releases/download/vX.Y.Z/sixta-deploy-vX.Y.Z.tar.gz`
does the same without `gh`.)

## Docker Compose

    cp .env.example .env                       # SIXTA_VERSION
    cp example.env sixta.env && chmod 600 sixta.env && $EDITOR sixta.env
    cp /path/to/targets.yaml targets.yaml
    mkdir -p knowledge/client && cp /path/to/<customer>.md knowledge/client/
    docker compose up -d && ./smoke.sh

`example.env` names every variable and is pinned to the code by a test;
`sixta.env` is your copy. The MCP server binds the private compose network
and requires `SIXTA_MCP_AUTH_TOKEN`; the backend sends the same value. That
bearer travels in cleartext on the compose network, a bridge on this host
that nothing off it can read, and the backend refuses to send a token over
plain http to any host but loopback unless the link is stated private:
the compose file sets `SIXTA_MCP_ALLOW_PLAINTEXT_TOKEN=1` for exactly that
network. Split the two containers across hosts and that statement stops
being true: put TLS in front of the MCP server (an `https` URL) instead.
The web UI is on `127.0.0.1:8100`; to expose it, set `SIXTA_WEB_TLS_CERT`
and `SIXTA_WEB_TLS_KEY` (or a reverse proxy that passes SSE through
unbuffered) and change the bind on purpose.

## Kubernetes

`k8s/sixta.yaml` is a Deployment of one pod with both containers, a Service
for the web port and a ReadWriteOnce claim. The header of that file says how
to split `example.env` into the Secret and the ConfigMap and how to bind a
managed identity on AKS. It also names a `ghcr-pull` registry secret: the
images are public and need none, so create it only if you mirror them into
a private registry of your own (after the import above, rewrite the
`image:` lines to it), or remove the `imagePullSecrets` lines. The
constraints are not optional: one replica, `Recreate`, and a disk-backed
claim (never Azure Files or NFS), because the web store is SQLite. Azure
Container Apps offers only Azure Files for persistent storage and is
therefore not a supported shape for the web store.

## RPM packages (RHEL 9 family hosts)

Each release also carries `sixta-mcp-tools-X.Y.Z-1.x86_64.rpm` and
`sixta-backend-X.Y.Z-1.x86_64.rpm`, signed with the Sixta packaging key
(fingerprint `80FA 1B7E 96B5 09B0 2869  3256 58E2 C5EB B870 397D`, public key `RPM-GPG-KEY-sixta`
beside them), with an SPDX SBOM of each binary and a checksum file per
package, `SHA256SUMS.sixta-mcp-tools` and `SHA256SUMS.sixta-backend`,
each listing the files its package's build uploaded (the key and the
deployment bundle among them). Download the whole release into one
directory:

    gh release download vX.Y.Z -R sixta-systems/sixta-releases -p '*' -D sixta-vX.Y.Z
    cd sixta-vX.Y.Z

(or each asset with `curl -LO https://github.com/sixta-systems/sixta-releases/releases/download/vX.Y.Z/<asset>`).
Then, as root on the host:

    gpg --show-keys --with-fingerprint RPM-GPG-KEY-sixta   # must match the fingerprint you were given
    rpm --import RPM-GPG-KEY-sixta
    sha256sum -c SHA256SUMS.sixta-mcp-tools SHA256SUMS.sixta-backend
    rpm -K *.rpm                                           # "digests signatures OK"
    dnf install ./*.rpm

Two things about that sequence. The key file and the fingerprint above come
from the same place, so one confirms only that the other is intact, not
that either is Sixta's: compare the fingerprint `gpg` prints with the one
Sixta gave you through another channel before you import. And `rpm -K` is
the check that matters: `dnf install` of a local file does not verify the
signature unless `localpkg_gpgcheck=1` is set in `/etc/dnf/dnf.conf`, so
run `rpm -K` as shown, or set that option and let `dnf` refuse an unsigned
or mis-signed package itself.

1. `/etc/sixta/targets.yaml` (owner `root:sixta`, mode 0640): the targets file.
2. `/etc/sixta/mcp-tools.env`: the credentials the targets file names by `*_env`.
3. `/etc/sixta/backend.env`: a copy of `example.env`; every CHANGEME.
4. `/var/lib/sixta/knowledge/client/<SIXTA_CUSTOMER_ID>.md` (optional).
5. `systemctl enable --now sixta-mcp-tools sixta-backend`, then `journalctl -u sixta-backend -f`.

| Path | What |
|---|---|
| `/usr/bin/sixta-mcp-tools`, `/usr/bin/sixta-backend` | the binaries |
| `/usr/lib/systemd/system/sixta-*.service` | the units (`User=sixta`, `ProtectSystem=strict`, `MemoryMax=512M`) |
| `/etc/sixta/*.env` | configuration; an upgrade keeps your edits and writes the new template as `.rpmnew` |
| `/var/lib/sixta` | backend state: `memory/`, `logs/`, `web/`, the shipped `knowledge/skills/`, your `knowledge/client/` |
| `/var/lib/sixta-mcp` | MCP server state: `manifests/` (empty; see the mcp-tools image doc for the binaries policy), `tasks/` |

The MCP server binds `127.0.0.1:8080` and the backend dials it there; on one
host no token is needed. Upgrade with `dnf upgrade` on both packages (the
units restart on upgrade; mcp-tools first when done by hand). No SELinux
policy module is shipped; the services run in the default unconfined service
domain. The web UI listens on `SIXTA_WEB_PORT`; set `SIXTA_WEB_TLS_CERT` and
`SIXTA_WEB_TLS_KEY` or keep the port behind a firewall.

## Databases reached by direct SQL connections only

Where every database in `targets.yaml` has a `sql` source and nothing
else, point `SIXTA_SCHEDULES_FILE` at this file:

    {"schedules":[{"analysis":"weather_forecast","interval":"1h"},{"analysis":"query_watch","interval":"1h"},{"analysis":"lifecycle_watch","interval":"24h"},{"analysis":"contention_watch","interval":"1h"}]}

No entry takes a `target`: each analysis covers every database in one
run, and an entry naming one sends an argument the tool does not
declare. The AWS watches, the census and discovery are not registered on
such an estate. On PostgreSQL (12 and later):

- Grant the role SIXTA connects as `pg_monitor`, which includes
  `pg_read_all_stats`. Without it other roles' sessions and replication
  rows are hidden, and SIXTA states those signals not read.
- Install `pg_stat_statements` for `query_watch`; the forecast also
  reads its summed calls and execution time (never statement text) for
  capacity.
- Capacity there is the server's, judged on its workload: transactions
  per second, the time per transaction and per statement, and the
  sessions running. Host CPU and memory cannot be read through a
  database connection and are not part of it. The databases on one
  server are read once per run and show the same verdict. Nothing new to
  schedule.
- Declare `storage_volume_bytes` under the target's `metadata` in
  `targets.yaml`: the size, in bytes as a whole number, of the one
  volume holding the data directory and `pg_wal`. It is what lets the
  storage dimension state free space; without it the data and WAL sizes
  are read and free space is stated not read.
- Contention is a reading at the moment of each run, not a measured
  window, and deadlocks are counted from the second run.

MySQL on a SQL connection alone has neither its replication nor its
data size read yet.

## What is baked in, what you mount

| | baked in | you supply |
|---|---|---|
| mcp-tools | the binary, CA certificates | `targets.yaml` (read-only); manifests and their binaries, if any (see the mcp-tools image doc) |
| backend | the binary, the web UI, `knowledge/skills/` | `knowledge/client/<customer>.md`; volumes for `memory/`, `logs/`, `web/`; optional schedules, prices and certification files |
| the RPMs | the same, with a systemd unit and an environment template each | the same files under `/etc/sixta` and `/var/lib/sixta` (see above) |

Volumes attach to `/opt/sixta/data/memory`, `/opt/sixta/data/logs` and
`/opt/sixta/data/web`, never to `/opt/sixta/data` itself: the skills live
there and a volume would hide them (the backend would log one WARN and
answer with no domain knowledge). Both compose and the pod spec follow this;
a test in the source repository keeps them to it.

## Probes and shutdown

- mcp-tools: `GET /livez`, `GET /readyz` on 8080 (ready once the targets
  file is parsed and the first cluster-discovery pass has finished; exempt
  from the token).
- backend: `GET /livez`, `GET /readyz` on `SIXTA_HEALTH_PORT` (ready once the
  tool registry has a tool, every listener is bound and, where a relay is
  configured, registration succeeded; back to 503 when an MCP server stops
  answering or shutdown begins).
- Shutdown: the backend prints at startup the grace period it needs (160
  seconds on default budgets: a 155-second drain plus 5 seconds to deliver
  the signal and exit); `stop_grace_period`, `terminationGracePeriodSeconds`
  and the unit's `TimeoutStopSec` carry it, and a test in the source
  repository keeps them at or above the printed figure.

## Logs

Both containers log JSON to stderr. `SIXTA_DEBUG=1` admits debug records.

## Microsoft Foundry

SIXTA reaches OpenAI models on Microsoft Foundry (Azure OpenAI) through the
resource's v1 API, authenticated with Entra ID by default, so no key exists
anywhere. `example.env`'s worked example is this shape.

### Environment

| Variable | Value | Why |
|---|---|---|
| `SIXTA_LLM_PROVIDER` | `openai` | selects the OpenAI adapter, which Foundry's v1 API speaks |
| `SIXTA_OPENAI_BASE_URL` | `https://<resource>.openai.azure.com/openai/v1/` | the resource's public name with the v1 path; `https` is required |
| `SIXTA_LLM_MODEL` | your Foundry **deployment name** | sent as the model; a deployment name is opaque, so it is checked for presence only, never against a list of model ids |
| `SIXTA_OPENAI_API_KEY` | leave unset | unset on an Azure OpenAI host selects Entra ID; set, it is sent as a resource key instead |
| `AZURE_TOKEN_CREDENTIALS` | `prod` | limits the credential chain to the environment, workload identity and managed identity; without it the chain also tries developer-tool credentials and keeps whichever answers first |
| `SIXTA_LLM_EFFORT` | optional: `low`, `medium`, `high`, `xhigh`, `max` | reasoning effort; `max` is lowered to `xhigh` unless the deployment name starts with `gpt-5.6`, because a name SIXTA does not recognise says nothing about which model family it serves (name the deployment `gpt-5.6-…` to keep `max`) |
| `SIXTA_LLM_MAX_RETRIES` | optional, default `4` | retries of a rate limit or a transient failure with seconds of backoff; a failure delivered inside the response stream is retried only before any output has begun |

plus the ordinary variables (customer id, MCP URL, data directory, web
port, and any Datadog keys), all named in `example.env`.

### Model

Deploy a GPT-5.6 model: on Foundry the family is `gpt-5.6-sol`,
`gpt-5.6-terra` and `gpt-5.6-luna` (there is no plain `gpt-5.6`).
`gpt-5.6-luna` has been run end to end with SIXTA (multi-turn reasoning,
tool errors, images, under a key and under Entra ID); Terra and Sol are the
same family and have not yet been run by Sixta. Do not use `gpt-5-mini`: it
does not keep its reasoning across turns the way SIXTA's investigations
need. Several deployments can sit side by side; switching is one line
(`SIXTA_LLM_MODEL`) and a restart.

### Identity

Whatever runs SIXTA needs the role **Cognitive Services OpenAI User** on the
Foundry resource. At startup SIXTA asks the credential chain for one token
for `https://ai.azure.com/.default` and refuses to start, with Azure's
reason, if none can be minted. That proves the identity exists, not that it
holds the role: Entra issues the token to any identity in the tenant, so a
missing role assignment shows as a 401 on the first investigation, not at
startup. A new role assignment can take a few minutes to take effect.

How the identity is created and bound depends on where SIXTA runs; SIXTA
itself needs no change between them.

- **Azure VM (Docker Compose or the RPMs).** Enable the VM's
  system-assigned managed identity and assign it the role. The process
  reaches it through the instance metadata endpoint (169.254.169.254); with
  Docker the container reaches it through Docker's default NAT, so do not
  block that address in the container's network. For a user-assigned
  identity instead, also set `AZURE_CLIENT_ID` to that identity's client id.
- **AKS.** Use workload identity: a user-assigned managed identity with the
  role, a federated credential on it for the cluster's OIDC issuer and the
  subject `system:serviceaccount:<namespace>:sixta`, then the ServiceAccount
  annotation and pod label already present (commented) in `k8s/sixta.yaml`.
  The workload identity webhook injects `AZURE_CLIENT_ID`,
  `AZURE_TENANT_ID` and the token file; set nothing else.
- **A host outside Azure.** Use a service principal holding the role:
  `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and `AZURE_CLIENT_SECRET` (keep them
  in the Secret, or in `sixta.env` with mode 0600), or a resource key in
  `SIXTA_OPENAI_API_KEY`.

### Endpoint, DNS and network

Use the resource's **public** name (`<resource>.openai.azure.com`), even
behind a private endpoint. With a private endpoint that name resolves
through the private DNS zone `privatelink.openai.azure.com` to the private
IP, and the TLS certificate is issued for the public name. The
`*.privatelink.*` names are Azure's intermediate records, and Microsoft says
not to call them
([Connect to private endpoints](https://learn.microsoft.com/en-us/azure/ai-services/cognitive-services-virtual-networks#connect-to-private-endpoints),
[Private endpoint DNS](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)).
Link that zone to the virtual network SIXTA runs in, or the name resolves to
the public address. SIXTA also accepts the resource's
`<resource>.services.ai.azure.com` and `<resource>.cognitiveservices.azure.com`
names; `openai.azure.com` is the one Microsoft documents for the v1 API and
the one SIXTA has been run against.

Outbound, SIXTA needs `https` (443) to the resource, and, for workload
identity or a service principal, to `login.microsoftonline.com`, where the
token is obtained (a VM's managed identity obtains it from the metadata
endpoint instead).

### Capacity

One investigation sends 200,000 to 400,000 input tokens in under a minute
(about seven model turns, most of it served from the prompt cache), and
Azure's tokens-per-minute estimate also counts the output limit of every
request (64,000 tokens on each of SIXTA's). In testing, a deployment of
50K TPM was rate-limited at the sixth turn of one investigation, and the
same investigation completed at 1,000K TPM. Plan on the order of **1,000K
TPM per investigation you expect to run at the same time**. SIXTA runs at
most eight at once (a person's questions, alert triage and the forecast's
investigations share that cap). Retries ride out the edge of a rate limit;
they are not a substitute for capacity.

### Rollout

1. Create the Foundry deployment and note its name.
2. Create and bind the identity, assign the role, and link the private DNS
   zone if there is a private endpoint.
3. Import the two images into your registry if pulls from GHCR are blocked
   (see "Pulling the images").
4. Start mcp-tools, then the backend. The backend's first log lines name
   the provider and `auth=entra_id`; run one question in the web UI to
   confirm the role (a 401 there means the role assignment is missing or
   not yet in effect).

### Known limits

- **Follow-up buttons.** GPT models do not offer the follow-up buttons on
  their own; on Slack and in the web UI SIXTA asks for them once after the
  answer, which costs at most one more, mostly cached, model turn per
  answer.
- **Content filter.** A request or answer stopped by Azure's content filter
  is reported as declined by the model. That path is covered by SIXTA's
  tests but has not yet met a real filtered response.
- **Sovereign clouds.** Entra ID is used only on public-cloud Azure OpenAI
  names; a resource in `*.azure.us` or `*.azure.cn` needs a resource key.
