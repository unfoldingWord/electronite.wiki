Welcome to the electronite wiki!

> Note: When building electronite you will need to download about 16 gb of source code.

## Linux / macOS
A script has been developed to make building electron a little more convenient. You can download it at https://gist.github.com/neutrinog/a1d8bd217b97084475dee4e089b852b3. To use it simply run the following commands in sequence.

1. `electron-tools.sh get https://github.com/unfoldingWord-dev/electronite@graphite` (uses our patched electronite code)
2. `electron-tools.sh build`
3. `electron-tools.sh dist`

After running the above commands you will have a release distributable of electronite at `./electron-gn/src/out/Release/dist.zip`

## Windows

Windows has a different script to aid in buildign electronite https://gist.github.com/neutrinog/9e5b4fdd0f80d764e737d066e8cb224d.

First install your dependencies. See https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#platform-prerequisites and https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#gn-prerequisites

Now you are ready to begin.

Fetch source code.
This accepts a branch or tag name that exists on https://github.com/unfoldingWord-dev/electronite.
This is the version of electronite that will be used.
```
electronite-tools.bat GET v7.2.1-graphite
```

Build electronite
```
electronite-tools.bat BUILD
```

Create distributable
```
electronite-tools.bat RELEASE
```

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