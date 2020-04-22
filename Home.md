Welcome to the electronite wiki!

> Note: When building electronite you will need to download about 16 gb of source code.

## Linux / macOS
A script has been developed to make building electron a little more convenient. You can download it at https://gist.github.com/neutrinog/a1d8bd217b97084475dee4e089b852b3. To use it simply run the following commands in sequence.

1. `electron-tools.sh get https://github.com/unfoldingWord-dev/electronite@graphite` (uses our patched electronite code)
2. `electron-tools.sh build`
3. `electron-tools.sh dist`

After running the above commands you will have a release distributable of electronite at `./electron-gn/src/out/Release/dist.zip`

## Windows

The official build instructions are at [/docs/development/build-instructions-gn.md](https://github.com/unfoldingWord-dev/electronite/blob/graphite/docs/development/build-instructions-gn.md). Be sure to look specifically at the [Platform prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#platform-prerequisites) and the [GN prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#gn-prerequisites).

After you have installed all of the dependencies and configured any environment variables (see links above) you are ready to begin building electronite. There is currently no script to automate the windows build, so the following commands must be executed manually in the windows command prompt.

> Unless otherwise noted, the following commands can be executed as is.

### Fetch Code
Create working directory
```cmd
mkdir electron-gn
cd electron-gn
```

Select the electronite source
```cmd
gclient config --name "src/electron" --unmanaged https://github.com/unfoldingWord-dev/electronite
```

Sync *just* electronite
```cmd
gclient sync --with_branch_heads --with_tags --nohooks --noprehooks
```

Checkout the appropriate version of electronite.
> NOTE: change `v6.0.7-graphite` to the tag you want to build.
```cmd
cd src\electron
git checkout v6.0.7-graphite
cd ..\..
```

Checkout modules and run hooks to install electron patches
```cmd
gclient sync --with_branch_heads --with_tags
```

### Build Release

Configure release variant.
> NOTE: change the path in `cc_wrapper` to the absolute path on your system.
```cmd
cd src
set CHROMIUM_BUILDTOOLS_PATH=%cd%\buildtools
gn gen out/Release --args="import(\"//electron/build/args/release.gn\") cc_wrapper=\"C:\Users\sandbox\Documents\electronite\electron-gn\src\electron\external_binaries\sccache\""
```

Build
```cmd
ninja -C out/Release electron
```

### Create Distributable

Remove debugging and symbol information
```cmd
electron\script\strip-binaries.py -d out\Release
```

Release
```cmd
ninja -C out\Release electron:electron_dist_zip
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