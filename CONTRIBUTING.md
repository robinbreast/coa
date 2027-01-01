# Feedback guidelines

Issues are public and searchable. Anyone with a GitHub account can submit
feedback without repository write access. Check existing issues first.

1. Reproduce the behavior in a fresh directory with invented names and data.
2. Choose **Bug report** or **Improvement**. Describe the smallest useful
   example, what you expected and what happened. Paraphrase errors.
3. Check every field before submitting. Leave out real paths, account names,
   hostnames, company details, URLs, source code, task IDs and prompts.
   Do not attach files or paste terminal output.

Example: “With two sample checkouts named `web`, I could not tell which
one setup would bind. I expected to review the selected folder before saving.”

## Submit from the terminal

On supported Linux and macOS builds, use `coa feedback issue` with an
approved GitHub CLI (`gh`) login for github.com. No repository checkout
or write access is needed. Your GitHub username and issue will be public.

Use the default github.com profile with a standard system or Homebrew
installation of `gh`. The CLI refuses GitHub token,
host and profile overrides, `XDG_CONFIG_HOME` and relative TLS trust
paths. If your organization requires those settings, keep them and use
the approved browser form. Never paste an access token into a feedback field.

1. Choose a bug or improvement, or select a draft by its local ID.
   To find the ID, open `coa feedback`, choose **Drafts** and select the draft.
2. Review the proposed issue. Enter cancels at either confirmation.
   Type `CONNECT` only if you may contact GitHub. This checks your
   GitHub identity and the public issue destination.
3. Check the displayed account, repository, title and body. If authorized,
   type the exact `PUBLISH` phrase shown. The CLI prints the issue URL.
   If delivery is uncertain, check the issue list before another attempt.

The CLI checks for common private details but cannot recognize every
secret. Posting leaves the local draft intact. Diagnostic reports are
never attached. If `gh` is unavailable, use **Issues → New issue**.

## Work devices

Follow your organization's software and disclosure policies. Keep feedback
internal unless you have permission to publish the specific example.
If you cannot reproduce it safely, leave it in your internal tracker.

`coa feedback` lets you opt into local diagnostic counts, review findings
and save a report locally. Collection starts disabled. A report can combine
activity across projects in the same operating system account. Even rare
counts can disclose information. Do not upload a report to this repository.

For a possible vulnerability, stop and read [SECURITY.md](SECURITY.md).
