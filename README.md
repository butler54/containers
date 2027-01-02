# containers

Utility container builds for personal use.
All are un-versioned.

## Categories

Each category has a build workflow under `.github/workflows/`; each image lives in
`<category>/<image>/Containerfile`.

| Category         | Registry                    | Workflow             | Notes                                    |
|------------------|------------------------------|----------------------|-------------------------------------------|
| `micro-quay`     | `quay.io/rh-ee-chbutler`    | `micro-quay.yml`     | Minimal single-purpose images             |
| `standard-quay`  | `quay.io/rh-ee-chbutler`    | `standard-quay.yml`  | UBI-based utility images                  |
| `standard-ghcr`  | `ghcr.io/butler54`          | `standard-ghcr.yml`  | Red Hat Hardened Image (`hi/*`) based utility images |
| `sandbox`        | `ghcr.io/butler54`          | `sandbox.yml`        | openshell/sandboxctl images                |

## `standard-quay` - UBI utility images

Full UBI 9 utility images built and published through GitHub Actions to Quay.

| Image dir | Published tag | Notes |
|-----------|---------------|-------|
| `standard-quay/perf-utils` | `quay.io/rh-ee-chbutler/perf-utils:latest` | Performance diagnostics with `sysbench`, PostgreSQL server/client and `pgbench`, `fio`, and `stress-ng`. Start an interactive shell with `podman run --rm -it quay.io/rh-ee-chbutler/perf-utils:latest bash`. PostgreSQL is installed but never starts automatically; explicitly initialize and start it for local testing, or use `psql` and `pgbench` with an authorized external service. |

## `standard-ghcr` — hardened multi-arch utility images

UBI-style utility images built on [Red Hat Hardened Images](https://images.redhat.com/)
(`registry.access.redhat.com/hi/*`), published to **GitHub Container Registry**
(GitHub-hosted CI + registry, using the built-in `GITHUB_TOKEN` — no external registry
secret needed). Multi-arch (`linux/amd64` + `linux/arm64`), built on native GitHub
runners and merged into a manifest list with `podman`, same pattern as `sandbox/`.

| Image dir           | Published tag                          | Notes                                                      |
|----------------------|-----------------------------------------|-------------------------------------------------------------|
| `standard-ghcr/trustee-bootstrap-helper` | `ghcr.io/butler54/trustee-bootstrap-helper:latest` | Static `bootstrap-helper` binary on `scratch`, built from a pinned [butler54/trustee-bootstrap](https://github.com/butler54/trustee-bootstrap) commit (see the Containerfile's `TB_COMMIT`). Init container of the Trustee CVM in the CoCo pattern POC. No shell: it only serves the unlock ceremony. |
| `standard-ghcr/qmp`  | `ghcr.io/butler54/qmp:latest`          | `qemu.qmp[tui]` (`qmp-tui`, `qmp-shell`, `qmp-shell-wrap`) on the RH Hardened `hi/python` image; no entrypoint, run e.g. `podman run --rm -it ghcr.io/butler54/qmp:latest qmp-tui <host> <port>` |
| `standard-ghcr/tailscale-exporter` | `ghcr.io/butler54/tailscale-exporter:latest` | Static `tailscale-exporter` binary from a pinned [adinhodovic/tailscale-exporter](https://github.com/adinhodovic/tailscale-exporter) release tag (see the Containerfile's `EXPORTER_TAG`/`EXPORTER_COMMIT`) on `scratch` plus the CA bundle — the exporter must reach `https://api.tailscale.com`. Consumer is minilab feature 019 (`specs/019-tailscale-exporter/`). |

## `sandbox` — openshell/sandboxctl images

Images consumed by the `sandboxctl` / `openshell` toolchain, published to **GitHub
Container Registry** (GitHub-hosted CI + registry, using the built-in `GITHUB_TOKEN` —
no external registry secret needed):

| Image dir              | Published tag                                             |
|------------------------|----------------------------------------------------------|
| `sandbox/base`         | `ghcr.io/butler54/openshell-sandbox-base:latest`         |
| `sandbox/standard`     | `ghcr.io/butler54/openshell-sandbox:latest`              |
| `sandbox/docs`         | `ghcr.io/butler54/openshell-sandbox-docs:latest`         |
| `sandbox/speckit`      | `ghcr.io/butler54/openshell-sandbox-speckit:latest`      |
| `sandbox/speckit-docs` | `ghcr.io/butler54/openshell-sandbox-speckit-docs:latest` |
| `sandbox/rea`          | `ghcr.io/butler54/openshell-sandbox-rea:latest`          |

- **Multi-arch** (`linux/amd64` + `linux/arm64`), built on native GitHub runners
  (`ubuntu-latest` + `ubuntu-24.04-arm`), base first, then the thin layers `FROM` it.
- **`base`** carries all heavy tooling (gcloud, Go, `oc`/`kubectl`, helm, `glab`, bun,
  Playwright Chromium, SpecKit, GSD, claude-mem, docling + CPU PyTorch, draw.io).
  MLflow tracing plugins are not baked into the image or enabled by default.
  Arch-specific downloads are parameterized by buildx `$TARGETARCH`.
- **No user-specific config** is baked in. Git identity is injected at sandbox creation
  by `sandboxctl` (from its `[identity]` config); the `GIT_USER_NAME` / `GIT_USER_EMAIL`
  build ARGs are an optional local-build override only.
- **opencode plugins:** the base image bakes `@dietrichgebert/ponytail`
  (exact-pinned in `sandbox/base/opencode/package.json`, Dependabot-tracked) into the
  sandbox global config root (`/sandbox/.config/opencode/plugins/ponytail/`) as the
  verbatim npm package. opencode 2.x auto-discovers plugins there, so every opencode
  sandbox starts with ponytail active even when the creating host stages no plugins —
  host staging merges over the bake (`dirs_exist_ok=True`), so a host copy stays
  authoritative whenever one is present. The pi ponytail extension is a separate pin
  (`sandbox/base/pi/packages.json`); its mode in pi sandboxes comes from the host's
  `~/.config/ponytail/config.json`, which `sandboxctl` stages (butler54/sandboxctl#331).
  A ponytail bump must move **both** manifests in one change — the `manifest-lockstep`
  CI job fails a PR that bumps only one — and then re-vendor the settings repo's copy
  (re-vendor procedure: `butler54/settings` `docs/ponytail-opencode.md` + `PROVENANCE.md`).
- **GSD** defaults to the `adaptive` model profile; the opus (high-end) tier is patched
  to `claude-opus-4-8[1m]` (Opus 4.8, 1M context) in the base catalog.
- **draw.io** is installed for headless diagram export via xvfb
  (e.g. `xvfb-run -a drawio --export --format png in.drawio`). The install is
  self-verifying at build time: apt resolves the .deb's dependencies from a fresh
  package list and the step fails the build if the binary can't launch headlessly —
  a broken draw.io can no longer ship silently.
- **Diagram DSLs (speckit-docs only):** the `speckit-docs` layer adds **D2**
  (`d2 in.d2 out.svg`; arch-parameterized, SHA256SUMS-verified install) and
  **Structurizr** (C4 models-as-code: `structurizr validate|export ...` via
  `openjdk-21-jre-headless`), completing the Mermaid + draw.io toolchain inherited
  from base. The supported pipeline is browser-free:
  `workspace.dsl` → `structurizr export -format mermaid` → `.mmd` → `mmdc` →
  `.svg`/`.png`. The layer bakes a default Mermaid config with
  `"securityLevel": "loose"` (required by Structurizr's Mermaid output) and the
  `mmdc` wrapper passes it unless the caller supplies their own config. Native
  Structurizr PNG/SVG export is deliberately **not** supported (preview-only
  upstream, and it needs a runtime Chromium download the sandbox network policy
  denies). The Structurizr `.war` is sha256-pinned in the Containerfile and
  downloaded at image-build time — no binaries are committed to the repo.
- **Reverse engineering (rea only):** the `rea` layer adds **REA**
  (rea.tools / npm `rea-agents`, exact-pinned) — reverse-engineering tools
  for the OpenCode agent — on a dedicated **Node 24** at `/opt/node24`
  (REA requires ≥ 24.22.1; base ships 22.22.1), plus the analysis stack it
  drives: **Ghidra** on a digest-pinned Temurin JDK 21 (the native
  decompiler is **built from the matching source tag on arm64** — official
  releases ship linux_x86_64 natives only, and the decompiler is a native
  C++ child process that cannot be reused cross-arch), **jadx** and
  **apktool** (Android), radare2/yara/binwalk/gdb+tshark/exiftool (apt),
  **pwndbg** (pinned tag, loaded via `/etc/gdb/gdbinit`), **wabt** (WASM),
  and pwntools/ROPgadget/mitmproxy (pip, into the base image's
  shared `/opt/venv`; ropper is absent — its filebytes dependency is
  broken on Python 3.14). The OpenCode integration is baked by REA's own
  supported path: `rea setup --client opencode --yes` runs at build time
  (seeded under `/sandbox/.config/opencode` + `/sandbox/.agents/skills`,
  which OpenCode discovers), with the Ghidra provider env forwarded into
  the MCP registration; `rea doctor` gates the build, and CI audits a real
  `rea decompile` through Ghidra on both arches — the only real proof the
  arm64 native decompiler works.
- **Pinning / updates:** the upstream base is pinned by manifest-list digest and bumped
  by **Dependabot** (`docker` + `github-actions` ecosystems). Raw `curl`-downloaded tools
  in the base (Go, `oc`, helm, `yq`, `glab`, draw.io) track "latest" and are refreshed by
  the **weekly scheduled rebuild**, not Dependabot.
- **Pinned AI CLI versions:** the AI CLIs baked into `sandbox/base` (`@opencode/cli`,
  `@anthropic-ai/claude-code`) are exact-pinned in **`sandbox/base/package.json`** — the
  single source of truth. The Containerfile installs from that manifest (kept on the
  image at `/opt/ai-cli-versions/` for auditing; each build's versions are also printed
  in the workflow job log), and **Dependabot** (`npm` ecosystem, `/sandbox/base`) opens
  weekly version-bump PRs — a version bump is a PR review, never a manual Containerfile
  edit. No floating `@latest` installs for these tools, so same-commit rebuilds are
  version-identical. PRs touching `sandbox/**` also trigger a build-only (no-publish)
  validation of the base image, so a bad bump fails visibly before merge.
