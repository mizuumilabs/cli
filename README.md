# mi

`mi` is the Mizuumi command-line tool for publishing bundles and running Spark and Daft jobs and Argo workflows.

## Install on Apple Silicon

Run this from a native arm64 terminal on a Mac with an Apple M-series chip.

```sh
curl -fsSL https://github.com/mizuumilabs/cli/releases/latest/download/install.sh | sh
```

If your shell needs a PATH update, the installer prints the command to run and the startup file to save it in. Run `mi --version` to verify the install. The installer verifies the archive's SHA-256 checksum and installs into `~/.local/bin`. To install manually, download the archive and checksum from the [releases page](https://github.com/mizuumilabs/cli/releases).

Run `mi --help` to see the available commands.
