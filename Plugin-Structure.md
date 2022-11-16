# Plugin Structure

In this monorepo, each plugin has its own folder with the name of its id, which contains all neccesary files to publish new plugins to [[thinger.io|https://thinger.io]].

## Neccesary files
Currently, there are three necessary files to be included for each plugin.
- [[Plugin file|plugin-file]]
- [[Readme|readme]]
- [[Changelog|changelog]]

In each one of the above links you'll find more information regarding the type, standard and content of each file.

## Optional files
The optional files are subject to the way in which the plugin is built, deployed and launched. As there are multiple options, for each plugin the files might even be new for the plugin being developed.

Some of the optional files could be:
- [[Dockerfiles|dockerfiles]]
- [[Configuration files|configuration-files]]
- [[Images|images]]

Of course, every plugin is different, so the optional files are not limited to the above types, and anything may be added as long as it it neccesary and is handled by either the build, deployment or execution of the plugin.
