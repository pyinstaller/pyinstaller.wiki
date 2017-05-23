# TODO: Update it for python3 branch, add mingw instructions or move this tutorial to manual.
# Building the PyInstaller Bootloaders on Windows x64 with free of charge software
## Prerequisites

### Windows Build Tools
[Windows Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools) are required to build extensions 
for Python 3.5 and above. Make sure to select both the Windows 8.1 SDK and the Windows 10 SDK options.

### Python
To run WAF, we need Python as well. Install the the latest minor version from [Python.org](http://python.org)

### git
For getting the source (and to be able to push back any changes), we need the git scm. Get it from https://msysgit.googlecode.com/files/Git-1.8.4-preview20130916.exe, install with default options (I enabled the git bash context menu in explorer as well).

## Building

### Checkout the source
Go to some directory (I used %HOMEPATH%) and open a Git bash there. Checkout pyinstaller with
```
git clone https://github.com/pyinstaller/pyinstaller.git
```

### Building
To run the build, open a terminal with python in the PATH. The following sets the PATH:
```
set PATH=%PATH%;c:\python27
```
Go to the boot loader source directory:
```
cd %HOMEPATH%\pyinstaller\bootloader
```
Now the boot loader can be build by running
```
python waf configure build install
```

### Testing the build
For running the tests we need to install pywin32. Install it with pip:

```
pip install pypiwin32
```

With that out of the way, the tests can be run using
```
cd %HOMEPATH%\pyinstaller\tests
python runtests.py -i
```
This only runs a small part of the tests. To get better coverage, we need to download the Python modules that are used during the tests. The `setupenv_windows.py` script does that automatically, but it requires setuptools to be installed.
To install setuptools it suffices to download the ez_setup.py script from https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py and run it. With the following commands most tests will run (hopefully):
```
cd %HOMEPATH%\Downloads
python ez_setup.py
cd %HOMEPATH%\pyinstaller\tests
python setupenv_windows.py -d %HOMEPATH%\Downloads
```
