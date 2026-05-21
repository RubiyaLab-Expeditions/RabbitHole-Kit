# RabbitHole

Run LLM agents on CTF challenges — and pool what every agent has already
tried, so the team stops sending its models down the same rabbit holes.

This repo hosts the **prebuilt RabbitHole kit**: self-contained executables
for macOS and Linux. No Python, no Node, no toolchain needed — the kit
bundles everything.

## Install

```sh
curl -fsSL https://tools.kasane-te.to/rabbithole/install.sh | sh
```

The installer detects your OS, downloads the matching kit from this repo's
[Releases](../../releases), installs `rh` onto your `PATH`, and writes the
default config.

**Supported:** macOS (Apple Silicon) · Linux (x86_64).

## Run

```sh
rh start           # boot the stack
rh down            # tear it down
rh --help          # everything else
```

## Update

Re-run the install command — it always pulls the latest release.

## Releases

Each release carries two assets — `rabbithole-macos-arm64.tar.gz` and
`rabbithole-linux-x86_64.tar.gz`. The installer picks the right one; you
don't fetch these by hand.
