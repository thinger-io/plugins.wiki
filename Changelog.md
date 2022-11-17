Each plugin must have and individual `CHANGELOG.md` file in its plugin directory.

This file will contain any important updates to the plugin version or dependencies, as well as any changes to the file structure, build, deployment or configuration files.

## Versioning

As some plugins are not built by us, and we just take their docker image and generate the necessary plugin files and settings to integrate with Thinger.io, versions would be more understandable if they followed the original software versioning, which most of the times aligns with Semver[^semver], and append the release number of our settings files, leaving plugins versions as follows:

- MAJOR.MINOR.PATCH-CONFIG (i.e.: jupyter/minimal:3.10.5-2)

Meaning, we download version 3.10.5 of jupyter/minimal image and have applied two updates over our integration files.

Our own developed plugins, would be versioned by semver standard[^sermver], so their integration will follow the same rules above described.

[^semver]: [[https://semver.org/|https://semver.org/]]
