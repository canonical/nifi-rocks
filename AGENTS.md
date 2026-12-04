# AGENTS.md

Rockcraft project for the Apache NiFi OCI image ("rock") used by the Charmed NiFi 2.x operator.
Each `<major.minor>/` directory (today `2.10/`) is a self-contained rock: `rockcraft.yaml`,
`nars.keep` (NAR allowlist), `scripts/start.sh` (Pebble entrypoint), `goss.yaml` and `goss_wait.yaml`.
There is no unit-test layer. The goss suite, run against the built image, is the test suite.

Read `DEVELOPING.md` before build or test work (tool install, kubeconfig) and `README.md` for the
runtime contract.

## Commands

Run from the repo root. The argument is the version **directory** (`2.10`), not `2.10.0`.

```sh
cd 2.10 && rockcraft expand-extensions   # schema check, no LXD, seconds (ignore pydantic warnings)
just pack 2.10           # -> 2.10/nifi_2.10.0_amd64.rock; needs LXD; ~3-4 min cold
just test 2.10           # pack + local registry + kgoss in the current kube context (ask first)
just clean 2.10
cd 2.10 && rockcraft build nifi          # rebuild one part (NAR pruning, set_prop) without packing
```

- kgoss always runs the whole `goss.yaml`, and no single-assertion command exists. Read the
  failing entry in the `just test` output instead.
- `goss_wait.yaml` failing on the first attempt is expected. It retries for up to 8 min.

## Workflow

1. Change every version directory the fix applies to. Run the schema check after each edit.
2. Run `just pack` after changing `rockcraft.yaml`, `nars.keep` or `start.sh`. Add or update a goss
   assertion for every behaviour change.
3. Report the checks you ran and the ones you skipped, with the reason (no LXD, no cluster). Say
   whether CI will actually test the change (see Gotchas).

## Conventions

- Comments in the YAML files and in `start.sh` explain why a setting exists. Keep them, and add
  one for any new non-obvious setting.
- Set NiFi defaults with `set_prop` in the `nifi` part. It fails the build if the key is missing
  upstream. Keep the defaults minimal, because the charm pushes its own `nifi.properties`.
- Keep writable paths under `/var/lib/nifi` or `/var/log/nifi`. Each one needs an entry in the
  `permissions` part (584792:584792, mode 770) and a goss check.

## Public interfaces

The NiFi charm, the git-integrator charm and `docker run` users depend on these. Don't change them
unless asked, and call out any breaking change.

- Pebble service `nifi` runs `/opt/nifi/scripts/start.sh` as `_daemon_` (584792). Check
  `nifi-ready` is TCP 8080 with `level: ready`. HTTP is anonymous on 8080 (`/nifi/`, `/nifi-api/`).
- `start.sh` env vars use the same names as the upstream `apache/nifi` image. Each one is a no-op
  when unset.
- The kept NAR set. Git-integrator needs the GitHub and GitLab NARs, and clustering needs the
  kubernetes NAR.
- Repeated values must change together. Port 8080 appears in `set_prop`, `nifi-ready`, both goss
  files and README. A changed `NIFI_WEB_HTTP_PORT` still leaves `nifi-ready` probing 8080.

## Gotchas

- **CI only tests directories whose `rockcraft.yaml` changed.** For example, PR #9 only touched
  `nars.keep` and `goss.yaml`. Its Tests job was skipped but CI still showed green. For changes
  like that, run `just test` locally or say the change is untested.
- **Version bump:** these must change together: `version`, the central-uploader artifact URL
  (it contains a build timestamp, so look it up on the release page), `source-checksum`, a
  `nars.keep` re-check, and the goss version strings.
- goss pins exact counts: `nar-keep-set-size` equals the number of entries in `nars.keep`, and
  `repos-on-var-lib` counts the `/var/lib/nifi` directory properties. Update them only when your
  change moves them.
- Some settings look redundant but are required:
  - Keystore and truststore are blanked. Without that, 2.10 dies loading `./conf/keystore.p12`
    even on HTTP-only.
  - `NIFI_OVERRIDE_NIFIENV=true`. Without it, logs go to `/opt/nifi/logs`.
  - The `tcp6:8080` port checks. Jetty only appears in `/proc/net/tcp6`.
  - The `java-cacerts` part, a workaround for
    [rockcraft#334](https://github.com/canonical/rockcraft/issues/334). Drop it only once the
    issue is fixed and `java-cacerts-populated` passes without it.
- `nifi-rock-license` and `deb-security-manifest` clone from GitHub `main`. A local `LICENSE` edit
  doesn't reach the image until it is merged.

## Boundaries

- **Always:** keep changes inside the requested scope and version directory, keep goss in sync,
  and preserve unrelated user changes.
- **Ask first:**
  - `just test`. It creates a pod and starts a Docker container named `registry` on :5000. Its
    exit trap stops and **removes** any container with that name.
  - Version bumps and checksum changes.
  - Removing a NAR.
  - Interface changes.
  - Edits to `.github/workflows/` or to the `pack`, `test` and `clean` recipes that CI calls.
  - `--destructive-mode`.
- **Never:**
  - Run interactive commands (`just run`, which is `kgoss edit`, or `rockcraft --debug`,
    `--shell` and `--shell-after`). They hang the session.
  - Recompute, loosen or remove `source-checksum`. A mismatch means the URL or artifact is wrong.
  - Weaken goss assertions to get a pass.
  - Bake credentials or a fixed `nifi.sensitive.props.key` into the image.
  - Push or publish images.
  - Retry or reconfigure LXD after provider errors. Report the error instead.

## Keeping this file current

Record only what an agent can't get from the code. Update this file in the same PR when a
command, CI behaviour or contract changes, or when an agent repeats a mistake. Delete stale lines,
and don't hardcode numbers that goss already pins.
