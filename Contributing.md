Due to the current project having its most and not all of it's core logic pulled out to a library, contributions can get a little hairy. 

This page should help clear that up a bit.

First off, some commands have been fully extracted to the library. Those commands can be found [here](https://github.com/driftyco/ionic-app-lib/blob/master/README.md).

The commands that have not been migrated, they core logic still lives in the CLI codebase.

For example - the [upload](https://github.com/driftyco/ionic-cli/blob/master/lib/ionic/upload.js) command has not been migrated yet. Any changes to it should be kept to the Ionic-CLI repository until it is extracted into the library.

The start command has been extracted. As you can see in the [start file](https://github.com/driftyco/ionic-cli/blob/master/lib/ionic/start.js), it will pull of command arguments and options and divert calls to the `Start` command from within the `ionic-app-lib` module.

## Pull requests

Any pull requests that have logic changing in the CLI should be [posted here](https://github.com/driftyco/ionic-cli/pulls). 

If your command change requires changing the ionic-app-lib, [post an issue](https://github.com/driftyco/ionic-app-lib/issues) with a link to that PR.