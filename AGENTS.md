# AGENTS.md

Short rules for AI agents. People follow the same rules. If this page and the documents disagree, the
documents win; then correct this page.

## What this is

BMC-Installer writes the BMC firmware from an SD card to the flash of a Turing Pi 2 board.

The full rules are in [BMC-Firmware](https://github.com/excavador-turing/BMC-Firmware/blob/hive/AGENTS.md).
They hold here too. Problems and ideas go to its issues and discussions.

## Check

`.github/workflows/ci.yaml` is the list of what must pass, with a test against a simulated flash chip.
A fault here can leave a board without a system: test the path that fails, not only the one that works.

## How a change lands

- A pull request against `master`, rebase merge only. A merge releases nothing by itself: BMC-Firmware pins a commit.
- No force push.
