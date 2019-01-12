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