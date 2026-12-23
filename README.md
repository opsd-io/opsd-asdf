<a href="https://opsd.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://opsd.io/logo_white.svg">
    <img src="https://opsd.io/logo_dark.svg" alt="OPSd" width="136" height="44">
  </picture>
</a>

# OPSd for asdf

Install the OPSd CLI with [asdf](https://asdf-vm.com/) and pin a version
for your project. The plugin downloads a published bundle and checks its
SHA-256 checksum before installing it.

## Install in a project

Use a supported platform (Linux x86-64 or macOS arm64). Check the
[installation guide](https://opsd.io/docs/installation) for the current
release and runtime requirements. Run the following in your project directory
with Git, curl, tar and a SHA-256 tool available.

```bash
asdf plugin add opsd https://github.com/opsd-io/opsd-asdf.git
asdf list all opsd
```

Skip the first command if the plugin is already installed. The list comes
from Git tags. A tag can appear before its downloads are ready. Choose a
[release](https://github.com/opsd-io/opsd-cli/releases) with the archive
for your platform and its checksum. Enter the version without the `v` prefix.

```bash
printf 'OPSd version (X.Y.Z) > '
read -r version && asdf install opsd "$version" && asdf set opsd "$version" && opsd version
```

Check the printed version and review the change to `.tool-versions`.
For older asdf releases, use `asdf local opsd "$version"` in the project.
To set a default for your user account, use `asdf set --home opsd "$version"`.

## How release selection works

- `bin/list-all` lists stable version tags. `bin/latest-stable` selects the newest matching tag.
- `bin/download` fetches `opsd_<version>_<os>_<arch>.tar.gz` from the matching `v<version>` release.
- `bin/install` installs the unpacked bundle in asdf's version directory.

The platform suffix is `linux_amd64` or `darwin_arm64`. The plugin checks
the matching `.tar.gz.sha256` file. Entries may use the archive name alone
or the historical `dist/` prefix. Older releases can provide the checksum
in `checksums.txt` instead.

## Test a different source

Leave these variables unset for normal installations.

| Variable | Purpose |
| --- | --- |
| `OPSD_RELEASE_GIT_URL` | Git repository used for version discovery. |
| `OPSD_RELEASE_BASE_URL` | Directory containing the selected archive and checksum. |
| `OPSD_RELEASE_OS` | Override the target operating system. |
| `OPSD_RELEASE_ARCH` | Override the target architecture. |

From the plugin checkout, check the script syntax with
`find bin -type f -exec sh -n {} \;`. The [plugin CI](.github/workflows/opsd-asdf-ci.yml)
tests version listing, download, checksum verification and installation using
a temporary bundle. See the [contribution guide](https://github.com/opsd-io/.github/blob/main/CONTRIBUTING.md)
for pull request conventions.

## Reporting Issues

Report problems in the repository where they occur:

- [ASDF plugin issues](https://github.com/opsd-io/opsd-asdf/issues)
- [OPSd CLI issues](https://github.com/opsd-io/opsd-cli/issues)
