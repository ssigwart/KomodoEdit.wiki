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
brew install yasm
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
cd mozilla
# Change 11.1 to correct version number
python build.py configure -k 11.1 --options=disable-webrtc --options='with-macos-sdk=/path/to/MacOSX10.11.sdk'
python build.py all
```

## Komodo Build
```bash
export PATH=`pwd`/util/black:$PATH   # Komodo's "bk" build tool
git submodule update --init
git submodule update --remote
bk configure -V 11.1.2-devel
bk build
```
### Running Komodo
```
bk run
```

### Resetting After Failure
```
cd mozilla/build/moz3500-ko11.1/mozilla
hg update --clean
```

# Rebasing
```bash
git fetch upstream
git merge upstream/master
```