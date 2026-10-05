# Install

Ariadne is a small Python package plus a native engine (the sogen emulator and a
Windows root). The package is portable; the engine is not, so pick the tier that
fits.

## Docker (recommended)

The emulator and toolkit are in the image. The Windows root is loaded at runtime
rather than baked in, since Microsoft's files are not ours to redistribute. Build
a root once (see "Build your own emulation root") or use one you already have.

```bash
scripts/engine.sh build
scripts/engine.sh up
scripts/engine.sh root root.zip
scripts/engine.sh run calls --exe c:/target.exe
```

## As a Python library

Install the package and its solver stack with pip. The engine is supplied
separately.

```bash
pip install -e .
```

Then put a sogen build on the path and point ARIADNE_ROOT at an emulation root.

```bash
export PYTHONPATH="$PWD:$PWD/lib:$PYTHONPATH"
export LD_LIBRARY_PATH="$PWD/lib:$LD_LIBRARY_PATH"
export ARIADNE_ROOT="$PWD/root/root"
python -c "import ariadne; print(ariadne.observe_calls('c:/target.exe'))"
```

`import ariadne` works even before the engine is present. Running something then
tells you what is missing.

## From the repo

`run.sh` sets all of that for you against the bundled lib/ and root/.

```bash
./run.sh -m ariadne.cli calls --exe c:/target.exe
```

## Build your own emulation root

The emulation root is a folder of Windows system files and registry hives the
emulator reads. Sogen ships a prebuilt one, but you can and often should build
your own, both to avoid redistributing Microsoft's files and to keep your own
machine's data out of it.

The scripts are vendored in `scripts/`: `create-root.bat` with its helpers
`grab-registry.bat` and `create-profile-dirs.ps1` (from Sogen, GPL-2.0). Together
they copy about 150 system DLLs from System32 and capture the machine's registry
hives (SYSTEM, SOFTWARE, SAM, NTUSER.DAT, and more) into a folder named `root`.

Because they capture that machine's registry, build the root on a clean, isolated
Windows virtual machine that holds nothing traceable to you: a fresh install, a
generic computer name, and no personal accounts, files, or product keys.

1. Copy all three scripts from `scripts/` into one folder on the clean VM.
2. In that folder, open an Administrator command prompt and run:

   ```bat
   create-root.bat
   ```

   It writes a `root` folder next to the scripts (`root\filesys`, `root\registry`).
3. Zip that `root` folder, for example `root.zip`.
4. Copy the zip to the host and load it.

   Into the Docker engine:

   ```bash
   scripts/engine.sh up
   scripts/engine.sh root root.zip
   ```

   Or for native and library use, unzip it so the folder sits at `root/root` in
   this repo (the default emulation root), or put it anywhere and point
   `ARIADNE_ROOT` at it.

Each person builds their own root this way, so Microsoft's files never travel
through anyone else's distribution, and the root carries no identity but the
throwaway VM's.

