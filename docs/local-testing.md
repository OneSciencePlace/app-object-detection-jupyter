# Building and testing app-object-detection-jupyter on your own computer

How to build the image from this repository and run it the way OSP does. For
the design, see [how-it-works.md](how-it-works.md); for how OSP runs it, see
[osp-portal.md](osp-portal.md). Most of what applies to its base image applies
here too: app-jupyter's
[docs/local-testing.md](https://github.com/OneSciencePlace/app-jupyter/blob/main/docs/local-testing.md).

You need Docker on an Intel or AMD (amd64) machine, and Apptainer for the
second half (Linux only). On Apple Silicon the image builds under emulation
(`--platform linux/amd64`, slowly), but a session does not start.

## Build

```bash
docker build -t app-object-detection-jupyter:dev .
```

The build pulls its base, `ghcr.io/onescienceplace/app-jupyter`, named on the
`FROM` line. Its last step, `finish-build.sh`, prints `WARNING` lines for
anything amiss; one about the debugger is always there.

## Run with Docker

```bash
export OSP_APP_TOKEN=$(openssl rand -hex 32)
docker run --rm --user "$(id -u):$(id -g)" \
  -p 127.0.0.1:8888:8888 -v "$PWD:/home/ospuser" \
  -e OSP_APP_PORT=8888 -e OSP_APP_BIND=0.0.0.0 -e OSP_APP_TOKEN \
  app-object-detection-jupyter:dev
```

Then open `http://localhost:8888/?token=` followed by the token. Use
`localhost`, not your computer's IP address: the gate's cookie is marked
`Secure`, which browsers accept over plain `http` only on `localhost`.

The image's working directory is `/home/ospuser`, so that is where to mount
your folder. `-e OSP_APP_TOKEN` with no `=value` copies the token from your
environment, so it never appears on a command line; leave it out and the
container makes its own and prints the link.

### Why `--user`

The image runs as `ospuser` (uid 1000), so a bare `docker run` does not write
files owned by root. But uid 1000 is probably not *you*: on Linux, anything
the container writes into a mounted folder still comes out owned by uid 1000,
and if the folder is yours the container may not be able to write to it at
all. `--user "$(id -u):$(id -g)"` fixes both, and matches how Apptainer runs
it: as whoever starts it.

To reclaim files a previous run left behind:

```bash
sudo chown -R "$(id -u):$(id -g)" .
```

Your uid then has no entry in the container's `/etc/passwd`, so `whoami` fails
and `ls -l` shows numbers. Nothing breaks (only code that calls `getpwuid()`
notices), and Apptainer makes the entry itself, so this never happens on OSP.
If you want a name locally:

```bash
# 1. Let the entrypoint add one. /etc/passwd is group-writable in this image,
#    so running with group 0 is enough. You become `ospuser`
#    (OSP_APP_USER changes the name).
docker run --rm --user "$(id -u):0" ...

# 2. Or show the container your own identity, keeping your own gid.
docker run --rm --user "$(id -u):$(id -g)" \
  -v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro ...
```

## Run with Apptainer, as OSP does

```bash
docker save app-object-detection-jupyter:dev -o aodj.tar
apptainer build aodj.sif docker-archive://aodj.tar

export OSP_APP_TOKEN=$(openssl rand -hex 32)
export APPTAINERENV_OSP_APP_TOKEN="$OSP_APP_TOKEN"   # SingularityCE: SINGULARITYENV_OSP_APP_TOKEN
mkdir -p tmp
apptainer run \
  --contain --pid --ipc --cleanenv --no-mount bind-paths,cwd \
  --pwd "$PWD" --bind "$PWD:$PWD" \
  --env OSP_APP_PORT=8888 --env TMPDIR="$PWD/tmp" \
  aodj.sif
```

The flags on the `apptainer run` line are OSP's interactive run profile.
Under Apptainer the image's working directory and user don't apply: the
session opens in the folder you ran it from, as you. On a cluster node,
forward the port first (`ssh -L 8888:127.0.0.1:8888 <node>`).

To try a published image instead of your own build:

```bash
apptainer pull aodj.sif oras://ghcr.io/onescienceplace/app-object-detection-jupyter-sif:latest
```

## What to check

Two things only the `.sif` tests, because both pass under `docker run`
whatever happens:

- **The notebook was copied into your folder**, not opened read-only from
  `/app/notebooks/`: the file browser shows it in the working directory, and
  saving works.
- **The model runs without the network**: a cell that calls `model.predict`
  works on a machine with no internet access.

Also: a detection writes `<photo>_detected.jpg` and `detections.json` in the
working directory; restarting the session keeps your edits to the notebook;
**File > Shut Down** ends the session with exit status `0`.
