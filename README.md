# Preloop Drives

Declare a persistent disk for your workflow. On [Preloop](https://preloop.dev)
runners, Preloop attaches a per-key cache volume at the path you name before
the job starts; files written there survive into later jobs that declare the
same `key`. The step itself is a composite no-op marker — the declaration is
what matters, and Preloop reads it at dispatch, before your job runs.

```yaml
jobs:
  build:
    runs-on: preloop
    steps:
      - uses: preloopdev/preloop-drives@v1
        with:
          key: build-cache
          path: /mnt/build-cache
          size-mb: 16384

      - run: ./build.sh   # reads and writes /mnt/build-cache
```

Declare the drive **first**, before any step that uses the path. The
declaration must be a direct step of the workflow job (reusable-workflow
jobs count); a declaration nested inside your own composite action is not
seen at dispatch and attaches nothing.

> **Runner note:** attaching drives is a Preloop-runner feature. On other
> runners (e.g. GitHub-hosted) this action resolves and runs as a harmless
> no-op marker: it echoes the declaration and reports
> `cache-hit=false`, since no drive was attached.

## Inputs

All inputs are strings in `with:`. `key`, `path`, and `mode` must be static
(no `${{ ... }}` expressions) — they are read at dispatch, before the job
runs. A dynamic value there attaches nothing (with a warning in the job
log on Preloop runners).

| Input     | Required      | Default  | Meaning |
|-----------|---------------|----------|---------|
| `key`     | unless `mode` | —        | Disk identity within the repository. The same key in a later job attaches the same disk. |
| `path`    | unless `mode` | —        | Guest path the disk mounts at: absolute (`/mnt/build-cache`), `~/…` (home-relative), or workspace-relative. Must not be `/` or under a system directory (`/etc`, `/usr`, `/bin`, `/sbin`, `/boot`, `/proc`, `/sys`, `/dev`), and must not escape the workspace. |
| `size-mb` | no            | `8192`   | Size of a brand-new disk in MiB, clamped to 64–65536. Ignored once the disk exists. |
| `protect` | no            | `false`  | When `true`, only default-branch jobs may write the disk's head. Pull-request jobs read the disk but their writes are discarded; fork jobs do not read it at all unless `fork-read` is true. |
| `fork-read` | no          | `false`  | When `true`, fork PR jobs clone the trusted head and read whatever trusted jobs saved there. Default `false`: fork jobs get a fresh empty disk instead, so nothing saved on the trusted head (including any secret a trusted job wrote under a name the credential scrub does not list) is readable by fork-controlled code. Only opt in when disclosing the trusted head to the fork's author is acceptable. |
| `mode`    | no            | —        | Named preset supplying a default `key`/`path` (see below). An explicit `path:` overrides it. |
| `save`    | no            | `true`   | When `false`, the job reads the disk but its writes are discarded at finish (useful for matrix shards). Also accepts `${{ github.ref == 'refs/heads/main' }}` to save only on that branch. |

## Presets (`mode:`)

| Mode         | Key          | Path                        |
|--------------|--------------|-----------------------------|
| `pip`        | `pip`        | `~/.cache/pip`              |
| `uv`         | `uv`         | `~/.cache/uv`               |
| `poetry`     | `poetry`     | `~/.cache/pypoetry`         |
| `maven`      | `maven`      | `~/.m2/repository`          |
| `bundler`    | `bundler`    | `~/.bundle`                 |
| `playwright` | `playwright` | `~/.cache/ms-playwright`    |

Where a built-in volume kind already covers the cache — `go`, `cargo`,
`npm` / `yarn` / `pnpm`, `gradle`, `docker` — the preset attaches **no
second volume**: the built-in kind is already on the job. Naming an
explicit `path:` with such a mode declares a real drive at that path
instead.

## Outputs and environment

The action exposes a `cache-hit` output (`true` only when the clone came
from an existing head; `false` on a cold create, or when no drive was
attached):

```yaml
- id: drive
  uses: preloopdev/preloop-drives@v1
  with: { key: build-cache, path: /mnt/build-cache }
- if: steps.drive.outputs.cache-hit != 'true'
  run: ./cold-start.sh
```

On Preloop runners, each declared drive also publishes into the job
environment (key uppercased, non-alphanumerics folded to `_`):

- `PRELOOP_DRIVE_<KEY>_DIR` — the declared path;
- `PRELOOP_DRIVE_<KEY>_STATE` — `hit`, `cold`, or `unavailable`.

## Limits

- At most **4 drives per job**; further declarations are ignored.
- A job carries at most **9 cache volumes in all** (the five built-in
  kinds plus up to four drives).
- **Container jobs:** with a job-level `container:`, steps run inside a
  container while the drive mounts on the VM filesystem. Container steps
  do not see the drive at its path unless the path sits under the
  bind-mounted workspace — declare drives in non-container jobs.

## License

MIT — see [LICENSE](LICENSE).
