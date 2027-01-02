# Check, update and roll back

**No public installer or update is available yet.** These instructions
apply to an approved compiled Linux preview with `coa self` support.
Cloning this repository or pulling changes to `main` only updates the
documentation. The launcher looks for signed assets on GitHub Releases.

## Install a verified Linux preview with uv

When available, download the `coa_offline-…whl` platform wheel from this
repository's GitHub Releases. Use the release verification instructions
and an independently trusted key to verify the signed inventory and wheel
digest before installation. Stop if verification is unavailable or fails.
Do not install by package name from an index.

Use x86-64 Linux with glibc 2.36 or newer, `uv` and an existing Python
3.11 or newer. Check `command -v coa` first. If it finds an existing
installation, check its update instructions before making changes.
Set `WHEEL` to the absolute path of the verified local wheel:

```sh
uv tool install --no-config --offline --no-index --no-build --no-python-downloads \
  --link-mode copy "$WHEEL" &&
  bin=$(uv tool dir --bin --offline --no-config) &&
  test -n "$bin" &&
  "$bin/coa" --version &&
  "$bin/coa" self status &&
  export PATH="$bin:$PATH"
```

Stop if any step fails. The wheel installs the compiled launcher. The standalone archive offers
the same launcher without requiring Python. Both use `coa self update`
to switch runtimes. `uv tool upgrade` does not manage the active runtime.

## Check your installation

```sh
coa --version
coa self status
```

Check the version, release serial and rollback availability. If your
installation uses a Python wheel, follow the instructions supplied with
that wheel. If `self` is unavailable, consult your installer.

## Preview a runtime update

On an online-enabled launcher, once the public channel is available:

```sh
coa self check
coa self update
```

These commands contact GitHub without requiring a personal GitHub login.
The second command previews the change. Review the current and target
versions and runtime digest. If the launcher reports that it is already
current, there is nothing to apply.

Before switching, stop other writers and back up your account and companion
data. Replace `PLAN` with the approval digest from the preview:

```sh
coa self update --apply --approve PLAN
coa self status
coa --version
```

This switches the runtime for your account. The installed launcher stays
in place. A launcher upgrade requires a separately verified installation.

## Choose an exact version

Replace `VERSION` with an approved preview version. The launcher checks
retained runtimes first and may then contact GitHub.

```sh
coa self update --version VERSION
coa self update --version VERSION --apply --approve PLAN
```

Use the plan from that exact preview. An older version can omit security
fixes. Confirm you have matching backups before downgrading.

## Stay offline

Set `DIR` to a trusted directory containing `release.json`, `release.sig`
and the runtime archive named in the manifest. Keep `--from` on every
command to prevent online lookup.

```sh
coa self check --from "$DIR"
coa self update --from "$DIR"
coa self update --from "$DIR" --apply --approve PLAN
```

If verification fails, stop and check the release source. Never remove
the selection history to bypass a refusal.

## Roll back

If `coa self status` shows a previous runtime, preview the rollback and
use its own approval digest:

```sh
coa self rollback
coa self rollback --apply --approve ROLLBACK_PLAN
coa self status
```

Rollback changes the runtime. It does not restore your files or databases.
Check your projects and a known checkpoint before resuming work.
