# coa

**Keep project instructions in Git and pick up a task where you left off.**

`coa` is a command-line tool for working across Git repositories. A *companion*
is a separate repository for shared procedures, skills and lessons. Each
developer connects it to their own checkouts. Local paths and task checkpoints
stay on that developer’s machine.

> **Availability:** This repository hosts documentation and public feedback.
> There is no public installer yet. The examples below require an approved
> installation of `coa`. Cloning this repository only downloads the guide.

### Already have coa?

Run `coa --version` and `coa --help`. Older builds without `self`
require the instructions supplied with that installation.

- **Compiled Linux preview:** On builds with online updates enabled,
  `coa self check` contacts GitHub. To check offline, use
  `coa self check --from "$DIR"` with a signed release directory.
  `coa self update --version VERSION --from "$DIR"` previews an exact
  upgrade or downgrade from that directory.
- **Private Python installation:** `coa self check` shows local update instructions.
  Use the verified wheel and digest supplied by your administrator.

Review backup requirements before approving a change. No public update is available yet.
Do not install a similarly named package from a registry.

![Four steps: preview atlas, create its Git repository, confirm the local web binding, and verify web is active](docs/demo.gif)

*Illustrated terminal demo with selected output from a disposable workspace.
The same steps are written out below.*

## Try it with one project

Use an empty practice directory containing a Git checkout named `web`.
The new companion, `atlas`, will sit beside `web`. No hosted repository
or AI account is needed for this exercise.

### 1. Preview the files

```sh
coa --version
coa doctor
pwd
coa new atlas --project web --git-init
```

Keep the directory printed by `pwd` for setup. Review the proposed files,
project name and destination. If `atlas` already exists, stop and choose
a fresh name.

### 2. Create and connect

```sh
coa new atlas --project web --git-init --apply
cd atlas
git status --short
coa setup
```

Enter the parent directory from step 1. Select the number beside the intended
`web` checkout. Confirm only when the proposed path and role are correct.
`--git-init` creates a local Git repository. It leaves the files unstaged.

### 3. Check the result

```sh
coa projects
(cd ../web && coa projects)
```

Look for `1/1 bound` and a `*` beside `web` in the second command.
If the checkout is wrong, inspect `coa projects --manage` from `atlas`
before starting work.

### 4. Resume a task

From `web`, run `coa start "Check the empty search result"`. Confirm the
task and keep its ID. Replace `ID` in the commands below:

```sh
coa checkpoint ID
# Open another terminal in web.
coa resume ID
# After checking the result:
coa finish ID
```

Before sharing `atlas`, review the generated files and ignore rules.
Keep local state, credentials and private notes out of Git. Commit only
approved material, then run `coa sync --root .` from `atlas`. Other
developers run `coa setup` against their own checkouts.

### 5. Check what the next task can reuse

On supported builds, use `coa finished ID` to review the private result
and optional lesson. `coa resume ID --lessons` shows matching reminders
for an active task. A private draft stays on your machine.

Before sharing advice, test it on a second example and a case where it
should fail. Write only the reusable guidance in `atlas`, review the diff,
commit it and sync. Check `coa search --here --kind doc --query "empty search"`
from a clean, configured clone. Correct or withdraw advice through Git.

For private team review, run `coa improvement list --root .` in `atlas` to see local
proposals. Use your team's approved review process for sharing them.
Keep companion proposals and their decision receipts out of public issues.

## Give feedback

Use **Issues → New issue** or check `coa feedback --help` for terminal
submission. On builds that list `issue`, run:

```sh
coa feedback issue
```

Choose a bug, an improvement or one saved draft. Review the text locally,
then verify the GitHub account and destination before posting. The command
prints the issue link after GitHub confirms publication.
Read the [feedback guidelines](CONTRIBUTING.md) first. Use fictional examples.
**Never post diagnostic exports, logs, screenshots or work data.**
`coa feedback` alone opens the local menu and never submits an issue.

For vulnerabilities, follow the [security policy](SECURITY.md).
