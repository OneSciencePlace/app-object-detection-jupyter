# Making your own tutorial app from app-object-detection-jupyter

This image is app-jupyter plus a few packages, a model, a tutorial notebook
and two session hooks. Copy it to make a Jupyter app that opens on a tutorial
of your own, with the data or model it needs built in. For an image that only
needs a list of packages, copy
[app-jupyter-scipy](https://github.com/OneSciencePlace/app-jupyter-scipy)
instead: it is simpler.

## 1. Copy the repository

```bash
git clone https://github.com/OneSciencePlace/app-object-detection-jupyter app-jupyter-<topic>
cd app-jupyter-<topic>
rm -rf .git && git init -b main
```

Name it `app-jupyter-<what it is for>`, lowercase, words joined by hyphens
(OSP's naming conventions, in
[osp-conventions](https://github.com/OneSciencePlace/osp-conventions)).

## 2. Your packages

- **Python packages** go in `requirements.txt`, one per line, pinned
  (`name==version`). Remove the ones you don't need: the torch lines (and the
  `--extra-index-url` line that fetches PyTorch's CPU-only build), Ultralytics.
  Keep `ipywidgets` if your notebook has sliders or buttons. Don't list
  JupyterLab: it comes with the base.
- **System packages** go in `apt.txt`, by their Debian names, only when a
  Python package needs one. `libgl1` and `libglib2.0-0` are there for OpenCV.

## 3. Your tutorial

1. Replace `notebooks/object_detection_tutorial.ipynb` with your notebook.
   Everything in `notebooks/` is built into the image at `/app/notebooks/`.
2. In `session.d/70-tutorial.sh`, change the notebook's name to yours, or
   leave the hook as it is and set `OSP_NOTEBOOK` to your notebook's name in
   the `Dockerfile` (`ENV OSP_NOTEBOOK=my_tutorial.ipynb`).

The hook copies every notebook in `/app/notebooks/` into the working directory
when a session starts, never over an existing file, and opens JupyterLab on
`OSP_NOTEBOOK`. Your notebook should read and write relative to the working
directory, which is where users' files are.

## 4. Data or a model, built in

In the `Dockerfile`, the build steps between `install.sh` and
`finish-build.sh` download the model weights to `/app/yolo11n.pt` and copy the
notebooks. Replace them with what your tutorial needs:

- Download everything at build time, to a fixed path under `/app`. On a
  cluster the image is read-only and the machine is often offline.
- Point your notebook at that path, or at an environment variable with that
  path as its default (this image uses `APP_MODEL`).
- Keep `finish-build.sh` the last `RUN` line, run as root.

## 5. Session hooks

`session.d/60-ultralytics.sh` gives Ultralytics a settings folder of the
session's own. Delete it if you removed Ultralytics. To add a hook of your own
(an environment variable a package needs, a file copied in at start), follow
app-jupyter's
[osp/session.d/README.md](https://github.com/OneSciencePlace/app-jupyter/blob/main/osp/session.d/README.md).

## 6. Test it, publish it

1. Build and run it on your own computer: [local-testing.md](local-testing.md),
   with your image's name. Check that the notebook is copied into your
   folder, and that it runs with no network.
2. Put it on GitHub under `OneSciencePlace`: every push to `main` builds and
   publishes `ghcr.io/onescienceplace/<repository>` and its `.sif`.
3. Release it with a git tag, `v1.0.0` for the first.
4. Rewrite `README.md` and `OVERVIEW.md` for your app, and drop what is about
   the batch app.
5. Ask OSP staff to validate it before it is offered to other users
   ([osp-staff.md](osp-staff.md)).

More on the build tools (what they install and check, packages that start
servers): app-jupyter's
[docs/build-your-own.md](https://github.com/OneSciencePlace/app-jupyter/blob/main/docs/build-your-own.md).
