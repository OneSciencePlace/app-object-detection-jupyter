# app-object-detection-jupyter: for OSP staff

What OSP staff test and validate before OSP offers this image, and when. The
procedures are in OSP's internal `osp-ops` repository
(`runbooks/validate-system.md`, with the scripts in `tools/`); this page has
what is particular to this image. How OSP runs the image is in
[osp-portal.md](osp-portal.md); how to set it up in the portal, in
[osp-app-setup.md](osp-app-setup.md).

## Validation

Before the portal offers an interactive image on a system, three validations
must pass: the system, the image (by digest) and the two together, through the
Satellite proxy. They are recorded in OSP's internal `osp-ops` repository
(`inventory/validations.yml`). Every rebuild, a release included, is a new
digest and is validated again.

## Testing before a release

No tests of its own (app-jupyter's `test/run.sh` covers what it inherits).
Part B, from an `osp-ops` checkout, on the build to be released (`sha-<short>`
for a branch build, or the digest of `latest` for a change made on `main`),
and again on the release. No `--kernel-code`: Ultralytics and torch start no
servers in normal use. Expect one WARN, "the kernel offers no debugger", on
app-jupyter `4.6.3-osp4` and later (plan D-13):

```bash
bash tools/validate.sh app --kind web \
  --image ghcr.io/onescienceplace/app-object-detection-jupyter-sif:<tag> \
  --by "<your name>"
```

The order of a release, and what every repository runs: `osp-ops`,
`runbooks/validate-system.md`, "What to run, per repository".
