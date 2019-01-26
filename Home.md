# Debugging
## Logging
- You can enable CodeIntel logging in `/Applications/Komodo Edit 11.app/Contents/Resources/components/koCodeIntel.py`:
```Python
cmd = [koDirSvc.pythonExe, "-O",
  join(koDirSvc.supportDir, "codeintel", "oop-driver.py"),
  # Warning
  #"--log-level", "30",
  # Info
  #"--log-level", "20",
  # Debug: WAY TOO VERBOSE
  #"--log-level", "10",
  "--import-path", koDirSvc.komodoPythonLibDir,
  "--database-dir", join(koDirSvc.userDataDir, "codeintel")]
```
# Copying CodeIntel Files to Real App
```bash
# Most Files
rsync -urlcv --exclude pythoncile2.py --exclude '*.cix' src/codeintel/lib/codeintel2/ /Applications/Komodo\ Edit\ 11.app/Contents/Resources/python/komodo/codeintel2/
# PHP
rsync -urlcv src/udl/skel/PHP/pylib/ /Applications/Komodo\ Edit\ 11.app/Contents/Resources/distribution/bundles/php_language@ActiveState.com/pylib/
```

# Building
## Setup
```bash
brew install autoconf@2.13
brew install yasm ccache

# Update MinimumSDKVersion
defaults read /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Info.plist
defaults write /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Info.plist MinimumSDKVersion -string "10.9"

open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg
```
Download Xcode 6.4 from https://developer.apple.com/download/more/.
Open, but don't install.
```bash
(cd /Volumes/Xcode/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs; tar cf - MacOSX10.9.sdk | gzip -c > ~/Downloads/Xcode109SDK.tar.gz)
```
Unzip Xcode109SDK.tar.gz somewhere.

## Initial Build
```bash
sudo rsync -urlt ~/Downloads/MacOSX10.9.sdk/ /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk/
# Download Xcode 5.1 and then run the following from appropriate directory.
sudo rsync -urlt MacOSX10.8.sdk/ /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk/
cd mozilla
export MACOSX_DEPLOYMENT_TARGET="10.9"
# Change 11.10 to correct version number (.10 is used for development builds)
python build.py configure -k 11.10 --options=disable-webrtc --options='with-macos-sdk=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk'
python build.py all
```

## Komodo Build
```bash
export MACOSX_DEPLOYMENT_TARGET="10.9"
export PATH=`pwd`/util/black:$PATH   # Komodo's "bk" build tool
git submodule update --init
git submodule update --remote
bk configure -V 11.10.1-devel
bk build
```
### Manual Fixes
- Make sure `mozilla/prebuilt/python2.7/macosx/Python.framework/Versions/2.7/lib/python2.7/config/Makefile` has `-isysroot` set to `MacOSX10.9.sdk`.
- Change `watchdog_fsevents.c` from `#include <Python/Python.h>` to `#include <Python.h>`
- Make sure `contrib/Conscript` has `-mmacosx-version-min=10.9`

## Running Komodo
```
export PATH=`pwd`/util/black:$PATH   # Komodo's "bk" build tool
bk run

# Quick rebuild and run
bk build quick && bk run
```

# Rebasing
```bash
git fetch upstream
git merge upstream/master
```