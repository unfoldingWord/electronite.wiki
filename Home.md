Welcome to the electronite wiki!


## Build Notes

The official build instructions are at [/docs/development/build-instructions-gn.md](https://github.com/unfoldingWord-dev/electronite/blob/graphite/docs/development/build-instructions-gn.md). Be sure to look specifically at the [Platform prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#platform-prerequisites) and the [GN prerequisites](https://github.com/electron/electron/blob/master/docs/development/build-instructions-gn.md#gn-prerequisites).

A script has been developed to make building electron a little more convenient. You can download it at https://gist.github.com/neutrinog/a1d8bd217b97084475dee4e089b852b3. To use it simply run the following commands in sequence.

1. `electron-tools.sh get https://github.com/unfoldingWord-dev/electronite@graphite` (uses our patched electronite code)
2. `electron-tools.sh build`
3. `electron-tools.sh dist`

After running the above commands you will have a release distributable of electronite at `./electron-gn/src/out/Release/dist.zip`

### Windows

We have currently been unable to successfully build electron (and consequently electronite) on Windows. This might be due to a missing prerequisite or the wrong version of a prerequisite. Once we have found the successful build path this page should be updated with *detailed* steps to reproduce the proper environment.
