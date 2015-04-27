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
- Install `Cython==0.19.2` (later versions [fail](https://groups.google.com/forum/#!topic/dedalus-users/yKpHQC665vM) due to Unicode issues).
- Make sure HDF5 is loaded and can be referenced:
```
module load hdf5
export HDF5_DIR=$TACC_HDF5_DIR
```
- Install `h5py >= 2.3.1`, or whatever yt asks for (pip currently installs `2.4.0`).
- To install matplotlib (attempt and fail with pip to at least get dependencies installed), you need to download the source and modify `extern/qhull/qhull_a.h` as described [here](http://scipy-user.10969.n7.nabble.com/Building-SciPy-on-Debian-with-Intel-compilers-td1888.html). Change 
```
template <typename T> 
inline void qhullUnused(T &x) { (void)x; } 
#  define QHULL_UNUSED(x) qhullUnused(x); 
```
to 
```
#define QHULL_UNUSED(x) (x) 
```
in `extern/qhull/qhull_a.h`. Full setup:
```
wget https://downloads.sourceforge.net/project/matplotlib/matplotlib/matplotlib-1.4.3/matplotlib-1.4.3.tar.gz
tar -xzf matplotlib-1.4.3.tar.gz
cd matplotlib-1.4.3/
nano extern/qhull/qhull_a.h # modify as described above.
python setup.py build
python setup.py install
```
- Install `sympy` with pip.
- yt installation works fine with pip provided module requirements are loaded/Python dependencies are installed, but update h5py to >= 2.3.1 if working with hdf5 data fails. 

## Enzo Setup
- Enzo setup is relatively painless. No need to use the install script, but follow the [bootcamp instructions](http://enzo-project.org/BootCamp.html) to compile manually from source.
- Load `hdf5` and other required modules as noted in the install script.
- You might need to set environment variables (e.g. `HDF5_DIR`) for hdf5.
- Run `make machine-tacc-stampede` to use the built-in `Make.mach.tacc-stampede` makefile (name varies depending on enzo version).
```
hg clone https://rasmii@bitbucket.org/rasmii/enzo-dev
module load hdf5
export HDF5_DIR=$TACC_HDF5_DIR
cd enzo-dev/
./configure 
cd src/enzo
make machine-tacc-stampede-intel
make show-config
make
```