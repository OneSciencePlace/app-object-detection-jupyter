# How OSP runs app-object-detection-jupyter

For OSP staff. Everything about the session comes from the base image,
app-jupyter, so its
[docs/osp-portal.md](https://github.com/OneSciencePlace/app-jupyter/blob/main/docs/osp-portal.md)
applies here unchanged: the path from the portal to JupyterLab, the run
profile, the token, readiness, a persistent home, and what a session's exit
status means. This page has what differs.

## In the app definition

Nothing beyond app-jupyter's interactive profile. The image needs no GPU and
no extra bind: the model is built in, and the tutorial is copied into the job
directory at the start of each session. Optional settings
(`OSP_NOTEBOOK`, `OSP_SEED_NOTEBOOKS`) go in the app form's **Parameters** -> **Environment variables** box, as
`NAME=value`, never as `--env` in the container launch arguments; see the
[README](../README.md#settings).

## Images and versions

| Image | What it is | Pinned by |
|---|---|---|
| `ghcr.io/onescienceplace/app-object-detection-jupyter` | the Docker (OCI) image | Docker app definitions |
| `ghcr.io/onescienceplace/app-object-detection-jupyter-sif` | the Apptainer `.sif` | Apptainer app definitions, validation records |

The two have different digests. App definitions pin `<version>@sha256:<digest>`,
never `latest`. Versions are semver from `1.0.0`; a release is a git tag
`v<version>`.

The `FROM` line pins app-jupyter by tag and the **Docker** image's digest (not
the `.sif`'s). After an app-jupyter release, it moves to the new digest, the
image is rebuilt and released, and validated again. The Python pins move
together with app-object-detection's, so the two stay comparable
([how-it-works.md](how-it-works.md#pinned-versions)).
