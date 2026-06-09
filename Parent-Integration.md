# Parent Integration

dbl-buildroot is designed to be consumed as a git submodule by one or more downstream parent projects (also called "superprojects"). A superproject adds project-specific packages, configuration overlays, and CI on top of the base build system.

## Architecture

```
parent-repo/                    (superproject)
├── modules/dbl-buildroot/      (submodule)
│   ├── lib.nix                 mkProject entry point
│   ├── inputs.nix              canonical input URLs for target revisions
│   ├── nix/build.nix           hermetic build derivation
│   └── support/parent/         integration scripts
├── overlay/                    (BR2_EXTERNAL tree)
│   ├── external.desc
│   ├── Config.in
│   └── my-project.fragment     (defconfig overlay)
├── flake.nix
├── Makefile
└── .pre-commit-config.yaml
```

The submodule provides the following:

- `lib.mkProject`: Builds packages and devShells from a single call.
- `inputs.nix`: Revision-pinned input URLs, fetched by `lib.nix` to be inherited by parent flakes.
- `support/parent.mk`: Makefile fragment providing `make build`, `make develop`, `make update-dbl-buildroot`, and `make check-dbl-buildroot`.
- `support/parent/update.sh`: One-shot bumper for the submodule and all SHA pins.
- `support/parent/check-pinned-shas.sh`: Drift gate script.
- `.github/workflows/check-reusable.yml`: Reusable submodule-check workflow.
- `.github/actions/setup-nix`: Shared CI Nix-environment setup.
- `.github/actions/lockfile`: Composite `buildroot.lock` drift gate action.
- `.github/actions/build`: Composite build action.
- `.pre-commit-hooks.yaml`: Exported hooks for downstream repositories.

## Quick start

```bash
git init my-project && cd my-project
git submodule add git@github.com:deadbandlabs/dbl-buildroot.git modules/dbl-buildroot
modules/dbl-buildroot/support/parent/init.sh --name=my-project --board=myd-yf135
```

This generates everything from the template in `support/parent/template/`:

| Generated file | Purpose |
|----------------|---------|
| `flake.nix` | Nix flake calling `mkProject` with overlay and fragment |
| `Makefile` | Includes `support/parent.mk`; forwards `make` to submodule, provides `make build` for Nix |
| `overlay/` | BR2_EXTERNAL tree (external.desc, Config.in, fragment, package/Config.in) |
| `.pre-commit-config.yaml` | Hook IDs from submodule, SHA pinned |
| `.github/workflows/build.yml` | Calls `check-reusable.yml`, then `setup-nix` plus the `lockfile` and `build` composite actions at pinned SHA |
| `.envrc` | direnv integration |
| `.gitignore` | Standard patterns |
| `REUSE.toml` | License annotations |

After init, review the generated files, stage, and verify:

```bash
git add -A
make check-dbl-buildroot
make build
```

The first `make` command verifies that drift gates pass. The second performs a hermetic Nix build. Run `init.sh --help` for all options (copyright, board, etc.).

## Updating the submodule

```bash
make update-dbl-buildroot
make update-dbl-buildroot REF=v1.2.3
```

The first command advances the submodule to `origin/main`. The second advances to a specific tag.

This runs `support/parent/update.sh`, which:

1. Fetches and checks out the target ref in the submodule.
1. Propagates the new SHA to `.pre-commit-config.yaml` and all workflow `uses:` refs.
1. Runs consistency checks.

Stage everything it reports at the end:

```bash
git add modules/dbl-buildroot .pre-commit-config.yaml .github/workflows/
```

## Drift detection

One pre-commit hook catches drift of submodule references (SHAs) before it reaches CI:

| Hook | Script | What it checks |
|------|--------|----------------|
| `dbl-buildroot-pinned-shas` | `support/parent/check-pinned-shas.sh` | Submodule SHA vs. `rev:` in pre-commit config and `uses:@<sha>` in workflows |

This is a no-op when running inside the submodule itself (repositories without a `modules/dbl-buildroot/` directory).

Bumping the buildroot, nixpkgs, or buildroot-nix pins themselves is done by editing `modules/dbl-buildroot/inputs.nix` upstream and bumping the submodule pointer in the parent. There is no parent-side input to keep in sync.

## mkProject parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `name` | yes | - | Project name (derivation name) |
| `board` | yes | - | Board name; drives `defconfig` and `flashLayout` defaults |
| `nixpkgs` | no | self-fetched from `inputs.nix` | Override nixpkgs source |
| `buildroot` | no | self-fetched from `inputs.nix` | Override Buildroot source |
| `buildroot-nix` | no | self-fetched from `inputs.nix` | Override buildroot.nix |
| `defconfig` | no | `<board-with-underscores>_defconfig` | Override defconfig name |
| `flashLayout` | no | `board/<board>/flashlayout.tsv` | Override flash layout path |
| `extraExternalSrcs` | no | `[]` | Additional BR2_EXTERNAL trees |
| `configFragment` | no | `null` | Defconfig fragment to merge over base |
| `configFragmentDebug` | no | `null` | Additional defconfig fragment merged on debug builds only |
| `lockfile` | no | submodule's `buildroot.lock` | Project-local package lock (see below) |
| `system` | no | `"x86_64-linux"` | Target system |
| `extraDevShellPackages` | no | `[]` | Additional packages in development shell |

## Layered defconfig stacking

When a parent consumes the board layer through `support/parent.mk`, it can supply project-specific defconfig fragments that stack on top of the base configuration. The parent Makefile sets `DBL_BR_FRAGMENT` for the release fragment and, optionally, `DBL_BR_FRAGMENT_DEBUG` for an additional debug-only fragment. The merge proceeds in the following order:

```
base release defconfig
  + parent release fragment   (DBL_BR_FRAGMENT)
  + base debug fragment       (configs/myd_yf135_debug.fragment)
  + parent debug fragment     (DBL_BR_FRAGMENT_DEBUG, optional)
```

Release builds stop after the parent release fragment. Debug builds extend the stack with the base debug fragment and the optional parent debug fragment. Each later layer takes priority on conflicting keys, while keys matching `*_FRAGMENT_FILES` accumulate. Refer to the [defconfig merger](Build-Variants#defconfig-merger) for the merge semantics.

A parent Makefile selects the fragments as follows:

```make
DBL_BR_OVERLAY        := overlay
DBL_BR_FRAGMENT       := overlay/my-project.fragment
DBL_BR_FRAGMENT_DEBUG := overlay/my-project-debug.fragment   # optional
include modules/dbl-buildroot/support/parent.mk
```

The equivalent Nix build passes the same fragments to `mkProject`:

```nix
mkProject {
  name = "my-project";
  board = "myd-yf135";
  extraExternalSrcs   = [ ./overlay ];
  configFragment      = ./overlay/my-project.fragment;
  configFragmentDebug = ./overlay/my-project-debug.fragment;   # optional
}
```

The `support/parent.mk` forwarder injects `BR2_EXTERNAL_EXTRA`, `CONFIG_FRAGMENT`, and `CONFIG_FRAGMENT_DEBUG` into the submodule build automatically, so a plain `make` or `make debug` in the parent applies the correct stack without any further flags.

## Package lockfile

The build prefetches all Buildroot package sources from a `buildroot.lock`. The `lockfile` parameter defaults to the submodule's own lock, which only covers the base packages used by dbl-buildroot.

If your overlay adds packages (or bumps versions via `configFragment`), you must point `lockfile` at a project-local lock, or the build will fetch overlay sources at build time and may fail in the FHSEnv.

```nix
mkProject {
  # ...
  configFragment = ./overlay/my-project.fragment;
  lockfile = ./buildroot.lock;
}
```

Generate or refresh that lock from the merged (base plus overlay) config with:

```bash
make nix-lock
```

This writes `./buildroot.lock`; commit the result. The `make nix-lock` command builds the `#lockfile` flake output, which enumerates the overlay-selected packages from the same externals and merged defconfig as the real build. Re-run and commit it whenever you change package versions or add packages.

The generated `build.yml` calls the `lockfile` composite action, which regenerates the lock in CI and fails the build if the committed `buildroot.lock` is stale or missing.

## Local development

```bash
make develop
make build
make sdk
make nix-lock
make
make debug
```

The `make develop` command enters the Nix development shell. The `make build` command performs a hermetic release build. The `make sdk` command produces the SDK tarball. The `make nix-lock` command regenerates `./buildroot.lock` after package changes. The plain `make` command starts an interactive Buildroot session (for debug, menuconfig, etc.). The `make debug` command builds the debug variant.
