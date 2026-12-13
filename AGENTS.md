# Guidance for coding agents

wlanpi-misc-packages builds packages for the WLAN Pi from newer upstream code
than the Debian archive has: hostapd, wpasupplicant, iw, iperf, iperf3, tmux,
wavemon, aircrack-ng and `wlanpi-linux-firmware`. Each package lives in
`debians/<package>`, and `package.sh` builds them. The README covers local
builds.

## Every change

- Comments explain why, not what. Keep a comment only for what the code
  cannot show: an outside constraint with its source, a `TODO` with an issue
  link, or a `ponytail:` note. No commented-out code, banners or change
  narration. The `comment lint` CI job checks added lines with
  `comment_lint.py` from WLAN-Pi/developers; `comment-ok: <reason>` on a line
  allows a real exception.
- Prove it works: nothing is done until it is verified. Fill in the
  "How it was verified" section of the PR template with the commands you
  ran, what they showed, and what you did not run.
- Subtract before you add: remove first, then build. Delete the dead code,
  unused dependencies and stale docs that a change makes obsolete before
  adding new ones.
- Document architectural decisions that are consequential or difficult to
  infer from the code. Explain why they were made, what constraints they
  impose and when relevant, their trade-offs. Remove obsolete decisions.

## Lint and test

CI runs these through `.github/workflows/lint.yml`. Run shellcheck over the
same tracked files as CI:

```bash
{ git ls-files '*.sh'
  git ls-files -s | awk '$1 == "100755" {print $4}' | xargs -r grep -l '^#!.*sh'
} | sort -u | xargs -r shellcheck -S warning
```

Run `actionlint` after changing a workflow.

CI also runs:

```bash
tests/test-next-package-version.sh
tests/test-apt-pins.sh
```

## Branch and PR rules

- PRs target `main`. Follow the
  [developer guide](https://github.com/WLAN-Pi/developers/blob/main/CONTRIBUTING.md).
- `package.sh` sets each package version. Do not edit
  `debians/<package>/changelog` by hand; the README explains the versions.
