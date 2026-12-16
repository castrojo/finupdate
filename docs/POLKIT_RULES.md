# Polkit Authorization Rules for Finupdate

Development and test hosts can skip the password prompt for the actions
finupdate triggers. The rule lives in
[`build-aux/49-finupdate.polkit.rules`](../build-aux/49-finupdate.polkit.rules);
that file is the only copy, so read it for the exact conditions.

## Install

```bash
just install-polkit
```

## What it authorizes (members of `wheel` only)

- `pkexec` of `/usr/bin/bootc`, `/usr/sbin/bootc`, and `finupdate-runner`
  installed in `/usr/bin` or `/usr/local/bin`
- reboot via logind
- starting and stopping `uupd.timer`

Passwordless `bootc` includes `bootc switch`, which can change the booted
image, so treat this rule as equivalent to giving `wheel` passwordless root.

The Flatpak build stages its runner under `/tmp`, which the rule deliberately
does not match, so polkit prompts for it.
