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
open /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg
```
Download Xcode 4.6.3 from https://developer.apple.com/download/more/.
Open, but don't install.
```bash
(cd /Volumes/Xcode/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs; tar cf - MacOSX10.7.sdk | gzip -c > ~/Xcode107SDK.tar.gz)
sudo mv ~/Xcode107SDK.tar.gz /Library/Developer/CommandLineTools/SDKs/
cd /Library/Developer/CommandLineTools/SDKs/
sudo tar xzf Xcode107SDK.tar.gz
sudo rm Xcode107SDK.tar.gz
sudo chown -R root:wheel MacOSX10.7.sdk
```

## Initial Build
```bash
cd mozilla
# Change 11.1 to correct version number
python build.py configure -k 11.1 --options=disable-webrtc --options='with-macos-sdk=/Library/Developer/CommandLineTools/SDKs/MacOSX10.11.sdk'
python build.py all
```
### Failed
```
 0:11.43 configure:19790: /usr/bin/clang -arch x86_64 -c  -std=gnu99 -fno-strict-aliasing -ffunction-sections -fdata-sections -fno-math-errno -pthread -DNO_X11 -Qunused-arguments  conftest.c 1>&5
 0:11.43 configure:19784:10: fatal error: 'linux/ethtool.h' file not found
 0:11.44 #include <linux/ethtool.h>
 0:11.44          ^~~~~~~~~~~~~~~~~
 0:11.44 1 error generated.
 0:11.44 configure: failed program was:
 0:11.44 #line 19783 "configure"
 0:11.44 #include "confdefs.h"
 0:11.44 #include <linux/ethtool.h>
```
### Resetting after Failure
```
cd mozilla/build/moz3500-ko11.1/mozilla
hg update --clean
```

# Rebasing
```bash
git fetch upstream
git merge upstream/master
```