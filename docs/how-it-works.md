# How app-object-detection-jupyter works

The design of the image, for people changing it or building something like
it. The session itself (the gate, kernels, the session directory, the
debugger) comes from app-jupyter and works as its
[docs/how-it-works.md](https://github.com/OneSciencePlace/app-jupyter/blob/main/docs/how-it-works.md)
describes.

## Two apps, one pipeline

```
app-object-detection            app-object-detection-jupyter
run.py --image photo.jpg  ─────▶  object_detection_tutorial.ipynb
      one shot, batch                cell by cell, with a slider
              │                                │
              └────── yolo11n.pt, <stem>_detected.jpg, detections.json ──────┘
```

The notebook is a re-expression of the batch app's `run.py`, not a
reimplementation. Deliberately identical:

| | both |
|---|---|
| Weights | `yolo11n.pt`, built in, found through `APP_MODEL` |
| Input | a path relative to the working directory |
| Annotated image | `<stem>_detected.jpg`, from `result.plot()`, written with `cv2.imwrite` |
| Structured output | `detections.json`: `{image, count, detections[{class, confidence, bbox_xyxy}]}` |
| Rounding | confidence to 4 decimal places, boxes to 1 |
| Default threshold | `0.25` |

Anything that reads the batch app's output reads the notebook's without
knowing which made it. The intended workflow: find a confidence threshold
here, on a few representative images, then pass it to the batch app as
`--conf` for the whole dataset. What the notebook adds is what a one-shot
program cannot show: a slider that reruns `model.predict` at a new threshold.

## `ospuser`, and where the notebook lives

The image declares `USER ospuser` (uid 1000) with home `/home/ospuser`, and
that home is the `WORKDIR`. So a plain `docker run` lands the session in a real
user's home, with a real `/etc/passwd` entry: `whoami` works, `ls -l` shows
names, and nothing runs as root.

Under Apptainer none of that applies: the container is always whoever started
it, and the image's `WORKDIR` is ignored in favor of the directory it was run
from (the job directory, under the run profile, where `$HOME` is a private,
empty folder for the session). Both cases end up in the same place, **the
session's working directory**, which is also where `run.py` reads and writes:
a path that works in the notebook works in the batch app.

`/home/ospuser` is mode `1777`, not `0755`, because the uid at run time is
whoever starts the container (`docker run --user`, or anyone under Apptainer),
and the tutorial hook has to be able to copy the notebook into it.

## Why the notebook is copied instead of opened

The master copy is built in at `/app/notebooks/`, read-only, like the model
weights. It cannot be the file you open:

- `/app` is inside the `.sif`, which is mounted **read-only**: the first save
  would fail.
- A mount over the home directory would hide anything built in there anyway.

So the session hook `session.d/70-tutorial.sh` copies it into the working
directory at every session start, before JupyterLab starts, and points
JupyterLab at it (`LabApp.default_url`, in a configuration file in the
session's private configuration folder; a `ServerApp.default_url` there would
be overridden by JupyterLab's own `/lab`). It **never overwrites an existing
file**, so edits survive a new session. If the working directory is not
writable, it says so on stderr and leaves the read-only master, which can
still be opened.

`OSP_SEED_NOTEBOOKS=0` turns the copying off; `OSP_NOTEBOOK` names the notebook
JupyterLab opens on.

## Caches

The library caches (`XDG_CACHE_HOME`, `YOLO_CONFIG_DIR`, `MPLCONFIGDIR`) point
into `/tmp` in the image, so something is writable in a read-only `.sif`. At
run time each moves to a folder of the session's under `$TMPDIR`
(`<job directory>/tmp` under the run profile), unless the job set its own:
app-jupyter moves `XDG_CACHE_HOME` and `MPLCONFIGDIR`, and this image's hook
`session.d/60-ultralytics.sh` moves `YOLO_CONFIG_DIR`.

## How it is built

The `Dockerfile` uses app-jupyter's build tools:

1. `FROM app-jupyter:<version>@sha256:<digest>` (the Docker image's digest).
2. `install.sh` installs `apt.txt` and `requirements.txt`, with JupyterLab,
   Jupyter Server and the kernel held at app-jupyter's versions, and adds the
   two hooks.
3. This app's own steps: the weights at `/app/yolo11n.pt`, the tutorial at
   `/app/notebooks/`, the user `ospuser` with home `/home/ospuser`.
4. `finish-build.sh`, last: strips setuid and setgid bits and checks the image,
   writing a `WARNING` for anything amiss (the debugger's is always there)
   without stopping the build.

Nothing in this image starts a server from a notebook unless the user's code
does (`torch.distributed`, for instance): the residual risk app-jupyter's
`osp/session.d/README.md` describes.

## Pinned versions

| What | Version | Where |
|---|---|---|
| Base image | `app-jupyter:4.6.3-osp4` (Python 3.14, JupyterLab 4.6.3, the kit's session files) | `Dockerfile` |
| ipywidgets | `8.1.9` | `requirements.txt` |
| Ultralytics | `8.4.131` | `requirements.txt` |
| torch / torchvision | `2.13.0+cpu` / `0.28.0+cpu`, CPU-only | `requirements.txt` |
| Model weights | `yolo11n.pt` | built in |
| Apptainer | `1.5.2` | `APPTAINER_VERSION` in the workflow |
| Actions | checkout v6, buildx v4, login v4, metadata v6, build-push v7 | the workflow |

The Python pins move together with app-object-detection's, on purpose: bump
them in both, or the two stop being comparable. JupyterLab moves only when the
`FROM` line moves to a newer app-jupyter.

The image is CPU-only. PyPI's default torch wheel is the CUDA build, which adds
roughly 2 GB that the `.sif` then carries to every compute node, so
`requirements.txt` takes torch from PyTorch's CPU index (`--extra-index-url`,
and the `+cpu` versions only that index has). For a GPU image, replace those
three lines with plain `torch` and `torchvision` pins; the base would then also
need CUDA's runtime, which app-jupyter does not have.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `OSP_APP_PORT` | `8888` | the one TCP port, the gate's |
| `OSP_APP_BIND` | `127.0.0.1` | the address the gate listens on; `0.0.0.0` only for a local `docker run -p`, or inside a Docker job's own network |
| `OSP_APP_TOKEN` | made up, and printed | the session's secret; from the environment only, never a command-line argument |
| `OSP_APP_TOKEN_NAME` | `token` | the URL parameter (and cookie) the token arrives in |
| `APP_MODEL` | `/app/yolo11n.pt` | the built-in weights; the batch app reads the same variable |
| `OSP_NOTEBOOK` | `object_detection_tutorial.ipynb` | the notebook JupyterLab opens on (`session.d/70-tutorial.sh`) |
| `OSP_SEED_NOTEBOOKS` | `1` | `0` copies no notebooks (`session.d/70-tutorial.sh`) |
