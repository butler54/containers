# Provenance

The vendored files in this directory — `index.ts`, `utils.ts`, and
`README.md` — are copied verbatim from the pi coding agent's plan-mode
example extension:

- Upstream: https://github.com/earendil-works/pi
- Path: `packages/coding-agent/examples/extensions/plan-mode`
- Commit: `b724007e7fd44d6daee0571443ebded8224b042a`
- Corresponding npm release: `@earendil-works/pi-coding-agent` 1.6.1

They are vendored (rather than fetched at build time) so the sandbox base
image builds deterministically with no build-time curl. `LICENSE` is the
upstream MIT license text, copied verbatim from the pi repository at the
commit above; it travels with the vendored code into the image via the
Containerfile's `COPY pi/plan-mode/ ...`.

`LICENSE` and this `PROVENANCE.md` are repo-added files, not part of the
upstream extension. Re-vendor by re-copying the three upstream files over
this directory — keep both companions, and update the commit hash above.

# Known limitations

The plan-mode extension's bash allowlist is **prompt-level enforcement,
not a security sandbox**. It filters commands the model is allowed to run,
but "read-only" utilities can still mutate state or execute arbitrary
code. Known bypasses accepted as-is at vendoring time:

- `find -delete` — `find` is allowlisted as file inspection, but
  `-delete` removes files.
- `curl | sh` — `curl` is not itself blocked, and piping its output to a
  shell executes arbitrary remote code.
- `sed`'s `w` (write-file) command — `sed` passes the allowlist as a
  read-only stream editor, but `w /path/file` writes to disk.
- `awk` system calls — `awk` scripts can invoke `system("...")` and shell
  redirections to run arbitrary commands.

These are accepted because the extension's purpose is to steer the agent
toward read-only analysis during planning, not to contain a malicious
one; the container/SCC boundaries provide the actual isolation.
