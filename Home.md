Welcome to the electronite wiki!

Before using these scripts you must install the [prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md). Just read the "Platform prerequisites" and "GN prerequisites" sections.

> Note: When building electronite you will need to download about 16 gb of source code.

Below are some scripts to help you compile electronite. Copy the correct script for your platform and make it executable.

* [Linux / macOS](https://gist.github.com/neutrinog/a1d8bd217b97084475dee4e089b852b3)
* [Windows](https://gist.github.com/neutrinog/9e5b4fdd0f80d764e737d066e8cb224d)

Running the scripts without arguments will display the following commands which you will generally want to execute in order:

1. `get <ref>` fetches all of the code. Where `<ref>` is a branch or tag.
2. `build` compiles electronite
3. `release` creates the distributable.

After running the above commands you will have a zipped file at `./electron-gn/src/out/Release/dist.zip`. You can rename this file and  upload it as an artifact to the proper release on Github.

## Caveats

### Delete `electron-gn`
To avoid errors when re-building, it is best to delete the `electron-gn` folder that is created as part of the build process. This is especially true when electronite has been updated and you will build the new version.

#### Delete cached repository
If you encounter errors while fetching the source code (this includes chromium) you may need to delete one of the cached repositories, or a lock file. Look through the console output to identify the repository that was being fetched when the download failed. Delete the identified repository from your `.git_cache` and also delete any `.lock` files. Re-run the download and it should succeed.

#### Disable your VPN
This problem has only been seen on some Linux systems.
It is necessary to disable any active VPNs on the computer in order to successfully download the source code. If you do not, you may get errors about not being able to reach one of the source code servers. If this occurs, delete the affected cached repository if any and try again after turning off your VPN.

#### Reset depot_tools repo
On windows you may get an error about `Your local changes to the following files would be overwritten by checkout`. And will report `Failed to update depot_tools`. You'll need to go to wherever you installed depot_tools and perform a `git reset HEAD --hard` to clear out the changes.