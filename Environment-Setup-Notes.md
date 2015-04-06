## Python setup
A Python virtual environment is set up in `$WORK/applications/pythonenv`. It can be activated from anywhere in the terminal with the `pythonenv` command.

### Installation notes:
- virtualenv installation was tricky without root access. Use `virtualenv.py` and don't try to install anything globally.
```
wget https://pypi.python.org/packages/source/v/virtualenv/virtualenv-12.0.7.tar.gz
tar xzf virtualenv-12.0.7.tar.gz
python virtualenv-12.0.7/virtualenv.py pythonenv
```
- Specify Python 2.7 when creating the virtualenv, because Stampede uses 2.6 by default.
- You can choose to use Stampede's built-in Enthought Python Distribution if you want (use the virtualenv's site packages when available, but fall back to Enthought site packages if something isn't installed. This could lead to version requirement awkwardness when installing new packages, so maybe `--no-site-packages` isn't a bad idea.)
- Symlink to Stampede's `libpython2.7.so.1.0`:
```
cd ~/.local/lib/
ln -s /opt/apps/intel13/python/2.7.9/lib/libpython2.7.so.1.0
```
- Edit `.profile` to include `export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:~/.local/lib/"`
- After having Stampede's Python loaded to run `virtualenv` and set up our `pythonenv`, disable it. Try `pip freeze` -- it should come up empty.
- When compiling SciPy, use Stampede's MKL lapack/blas libraries:  
```
export BLAS=/opt/apps/intel/13/composer_xe_2013.2.146/mkl/lib/intel64/libmkl_core.so 
export LAPACK=$BLAS
```
- Install `Cython==0.20.1` (later versions [fail](https://groups.google.com/forum/#!topic/dedalus-users/yKpHQC665vM)).
- Install h5py >= 2.3.1, or whatever yt asks for.
- Don't try to install h5py with pip. Run `module swap intel gcc`, export `HDF5_DIR` using `TACC_HDF5_DIR`, and install h5py manually from the h5py.tar.gz and not pip. You'll also need to reference `libmkl_intel_lp64.so` and `libiomp5.so`.
```
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/apps/intel/13/composer_xe_2013.2.146/mkl/lib/intel64/"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/opt/apps/intel/13/composer_xe_2013.2.146/compiler/lib/intel64/"
```
- yt installation works fine with pip provided module requirements are loaded/Python dependencies are installed, but update h5py to >= 2.3.1 if working with hdf5 data fails. 

## Enzo Setup
- Enzo setup is relatively painless. No need to use the install script, but follow the [bootcamp instructions](http://enzo-project.org/BootCamp.html) to compile manually from source.
- Load `hdf5` and other required modules as noted in the install script.
- You might need to set environment variables (e.g. `HDF5_DIR`) for hdf5.
- Run `make machine-tacc-stampede` to use the built-in `Make.mach.tacc-stampede` makefile.