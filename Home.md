Welcome to the electronite wiki!

Before using these scripts you must install the [prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md). Just read the "Platform prerequisites" and "GN prerequisites" sections.

Also, you'll want to build code from a properly tagged release because [other tooling](https://github.com/topics/electronite) expects a specific naming convention.
When tagging a new release of electronite use the same naming convention as electron with the addition of a `-graphite` suffix. For example if electron has a `v7.2.3` release, electronite will have a corresponding `v7.2.3-graphite` release.

> Note: When building electronite you will need to download about 16 gb of source code.

Below are some scripts to help you compile electronite. Copy the correct script for your platform and make it executable.

* [electronite-tools.sh for Linux / macOS](https://gist.github.com/neutrinog/95a95297310dd7e4c0b87a9093f999d8)
* [electronite-tools.bat for Windows](https://gist.github.com/neutrinog/9e5b4fdd0f80d764e737d066e8cb224d)

Running the scripts without arguments will display the following commands which you will generally want to execute in order:

1. `get <ref>` fetches all of the code. Where `<ref>` is a branch or tag.
2. `build` compiles electronite
3. `release` creates the distributable.

After running the above commands you will have a zipped file at `./electron-gn/src/out/Release/dist.zip`. You can rename this file and  upload it as an artifact to the proper release on Github. Here's the naming convention:

* `electronite-<version>-win32-x64.zip`
* `electronite-<version>-linux-x64.zip`
* `electronite-<version>-darwin-x64.zip`

Where `<version>` is the tagged release without the `-graphite` suffix. e.g. `electronite-v7.2.3-linux-x64.zip`

## Caveats

#### Delete cached repository
If you encounter errors while fetching the source code (this includes chromium) you may need to delete one of the cached repositories, or a lock file. Look through the console output to identify the repository that was being fetched when the download failed. Delete the identified repository from your `.git_cache` and also delete any `.lock` files. Re-run the download and it should succeed.

#### Disable your VPN
This problem has only been seen on some Linux systems.
It is necessary to disable any active VPNs on the computer in order to successfully download the source code. If you do not, you may get errors about not being able to reach one of the source code servers. If this occurs, delete the affected cached repository if any and try again after turning off your VPN.

## Help!

Check out this [Electronite playlist](https://www.youtube.com/playlist?list=PLf7IRQ2kP73kmC8y8gLQoHs4I26LzrRrq) on YouTube if you need some help using the scripts.