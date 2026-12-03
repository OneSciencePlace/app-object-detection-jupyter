# app-object-detection-jupyter

An object detection tutorial in JupyterLab. A notebook walks through finding
objects in a photograph, step by step, with a slider that reruns the detection
at a new confidence threshold so you can see what it keeps and drops. It uses
the same model, and writes the same results, as the batch app
[app-object-detection](https://github.com/OneSciencePlace/app-object-detection):
find a threshold here, then use it for a whole dataset there.

This repository builds the image
`ghcr.io/onescienceplace/app-object-detection-jupyter` and its Apptainer copy,
`ghcr.io/onescienceplace/app-object-detection-jupyter-sif`. It is built on
[app-jupyter](https://github.com/OneSciencePlace/app-jupyter), OSP's
JupyterLab base image.

## Try it

You need Docker. In a terminal, from a folder with a JPEG photo or two in it:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -p 127.0.0.1:8888:8888 -e OSP_APP_BIND=0.0.0.0 \
  -v "$PWD:/home/ospuser" \
  ghcr.io/onescienceplace/app-object-detection-jupyter:latest
```

Among the first lines it prints is one like this:

```
[session] entry path: /?token=3f9c…
```

Open `http://localhost:8888` followed by that path, for example
`http://localhost:8888/?token=3f9c…`. Use `localhost`, not your computer's
address. JupyterLab opens on the tutorial notebook.

The token in that link is a password for this one session. The container made
it up because you did not give it one; anyone with the link can use the
session, so don't share it. A line saying `whoami will fail (harmless)` is just
that; [docs/local-testing.md](docs/local-testing.md#why---user) explains it.

To stop, use **File > Shut Down** in JupyterLab, or press Ctrl+C in the
terminal. The image is built for Intel and AMD processors; on a Mac with Apple
Silicon a session does not start.

## Using the tutorial

- **Work down from the first cell.** Use one of your own photos, or upload one
  from inside JupyterLab.
- **The notebook is yours to edit.** It is copied into the folder you started
  from, and never copied over an existing one: start a new session and your
  edits are still there.
- **Results land in the working directory:** `<photo>_detected.jpg`, with
  boxes drawn on it, and `detections.json`, the same files the batch app
  writes.
- **Nothing is downloaded.** The model is built into the image, so the
  tutorial works on machines with no internet access.
- **Closing the tab does not end the session.** **File > Shut Down** does.

Everything else about the session (your own packages with `osp-venv`, the
debugger caution, outputs that need a re-run in a new session) is as in
[app-jupyter's README](https://github.com/OneSciencePlace/app-jupyter#using-jupyterlab-here).

## On OSP

On OSP you start the app from the portal, which runs the container on a
cluster or cloud machine and gives you a private `https://` link. The tutorial
is copied into the job's directory and opens there. Upload your photos from
inside JupyterLab.

To set the app up in a portal yourself, follow
[docs/osp-app-setup.md](docs/osp-app-setup.md). How OSP runs the image is in
[docs/osp-portal.md](docs/osp-portal.md).

## Settings

Set these with `-e NAME=value` (Docker) or `--env NAME=value` (Apptainer). On
OSP, put them in the app form's **Parameters** -> **Environment variables**
box, as `NAME=value` ([docs/osp-app-setup.md](docs/osp-app-setup.md)).

| Variable | Default | What it does |
|---|---|---|
| `OSP_NOTEBOOK` | `object_detection_tutorial.ipynb` | the notebook JupyterLab opens on |
| `OSP_SEED_NOTEBOOKS` | `1` | `0` copies no notebook into your folder |
| `APP_MODEL` | `/app/yolo11n.pt` | the model weights; the batch app reads the same variable |

The full list is in [docs/how-it-works.md](docs/how-it-works.md#variables).

## How it is built

The `Dockerfile` follows app-jupyter's
["Build your own Jupyter image on this one"](https://github.com/OneSciencePlace/app-jupyter#build-your-own-jupyter-image-on-this-one):
`FROM app-jupyter`, then `install.sh` for the packages, then this app's own
build steps (the model weights, the tutorial, a user `ospuser`), then
`finish-build.sh` last. Two session hooks in `session.d/` give each session
its own Ultralytics settings folder and copy in the tutorial. It is an example
of an image with build steps of its own.

To make a tutorial app of your own from this one (your notebook, your
packages, your data or model): [docs/build-your-own.md](docs/build-your-own.md).

## More documentation

| Document | For |
|---|---|
| [docs/build-your-own.md](docs/build-your-own.md) | making your own app from this one: your program, your packages, the command it runs |
| [docs/local-testing.md](docs/local-testing.md) | building the image and running it on your own computer, with Docker or Apptainer |
| [docs/osp-app-setup.md](docs/osp-app-setup.md) | setting the app up in an OSP portal, step by step |
| [docs/osp-portal.md](docs/osp-portal.md) | how OSP runs the image: the run options, the token, versions |
| [docs/osp-staff.md](docs/osp-staff.md) | for OSP staff: testing and validation before a release |
| [docs/how-it-works.md](docs/how-it-works.md) | the design: where the notebook lives and why it is copied, how it matches the batch app, the pinned versions |
| [OVERVIEW.md](OVERVIEW.md) | the short description shown to users |
| [app-jupyter](https://github.com/OneSciencePlace/app-jupyter) | the base image: the gate, kernels, the session directory, the build tools |

## Files

| File | What it is |
|---|---|
| `Dockerfile` | `FROM app-jupyter`, pinned by tag and digest; `install.sh`; this app's build steps; `finish-build.sh` last |
| `requirements.txt` | Python packages, pinned: CPU-only torch from PyTorch's index, ipywidgets, Ultralytics |
| `apt.txt` | system libraries OpenCV needs (`libgl1`, `libglib2.0-0`) |
| `session.d/60-ultralytics.sh` | session hook: Ultralytics' settings folder, per session |
| `session.d/70-tutorial.sh` | session hook: copies the tutorial into the working directory and opens JupyterLab on it |
| `notebooks/object_detection_tutorial.ipynb` | the tutorial; a read-only master copy, built in at `/app/notebooks/` |
| `.github/workflows/build-and-push.yml` | builds the image and its `.sif` on every commit to `main` and every release; the same file in every `app-*` repository |
| `docs/` | the documentation above |
