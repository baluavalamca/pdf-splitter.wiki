# Building the EXE

`build.ps1` creates a virtual environment, installs the requirements and packages the app with PyInstaller.

```powershell
cd C:\PDFSplitter
.\build.ps1              # one file:  dist\PDFSplitter.exe
.\build.ps1 -OneDir      # a folder:  dist\PDFSplitter\  (starts about 2 s faster)
.\build.ps1 -Clean       # delete .venv, build and dist first
.\build.ps1 -Python "C:\Path\to\python.exe"   # use a specific Python
```

- Needs **Python 3.11+ on the build machine only**. The script looks for Python 3.13, 3.12, then 3.11 under
  `%LOCALAPPDATA%\Programs\Python`, then falls back to `python` on the PATH.
- The resulting EXE runs on any Windows PC with nothing installed.
- **One file vs one folder:** the one-file EXE unpacks itself to `%TEMP%` on every start; the folder build skips that, so
  it opens faster. Distribute whichever is more convenient.

## Build from a short path

Build from something like `C:\PDFSplitter`. From a deep folder, pikepdf's native `_core` DLL fails to load with
*"The filename or extension is too long"* (the Windows `MAX_PATH` limit). The finished EXE isn't affected — it runs from
anywhere.
