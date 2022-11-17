This is the main file for every plugin, as it contains all neccesary metadata for its deployment.

The files name is `plugin.json` and follows the `package.json` standard for NPM packages[^package-standard] with additional elements neccesary to describe the build and deployment of the plugins withing the Thinger.io Platform.

## Required content
The most basic content that a `plugin.json` file must contain, its structure and description for each element is

```json
{
  "name" : "<id of the plugin, same as its directory name (lowercase and with hyphens in place of spaces)",
  "version" : "<current production version of the plugin",
  "description" : "<short description of the plugin",
  "author" : "<name or github alias for the integrator of the plugin>",
  "license" : "MIT",
  "repository" : {
    "type" : "git",
    "url" : "https://github.com/thinger.io/plugins.git"
  },
  "metadata" : {
    "name" : "<full name>",
    "description" : "<description of the plugin>",
    "image" : "<image url to display in Thinger.io Marketplace>",
    "icon" : "<icon url to display in Thinger.io sidebar>"
  }
  "tokens" : {
  }
}
```

[^package-standard] [[https://docs.npmjs.com/cli/v6/configuring-npm/package-json|https://docs.npmjs.com/cli/v6/configuring-npm/package-json]]
