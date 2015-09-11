|News   | |
|-------|--------------------------|
[**Python 3 support almost working**](https://github.com/pyinstaller/pyinstaller/tree/python3) | **If you have problems to get your application running, please have a look at [[If Things Go Wrong]] and [[How to Report Bugs]]** |
||Pull requests accepted only for [python3 branch](https://github.com/pyinstaller/pyinstaller/tree/python3).|
||Please for now test only `python3` branch even with Python 2.7

## About ##

PyInstaller is a program that converts (packages) Python programs into stand-alone executables, under Windows, Linux, Mac OS X, Solaris and AIX. Many packages are supported "out of the box". Check our compatibility list of [[Supported Packages]]. For more details about PyInstaller see [About page](About).

Feel free to [join us in the effort](Community). Please consult our [Milestones](https://github.com/pyinstaller/pyinstaller/milestones) to check our plans. Also usage reports are welcomed: let us know if PyInstaller works for you and how, or what problems you found in using it.

Check our list of [[Projects Using PyInstaller]].

### Bug Reports
**Please have a look at [[If Things Go Wrong]] and [[How to Report Bugs]], which will help us a lot on solving the bug.**

Look at the list of [[open bugs|https://github.com/pyinstaller/pyinstaller/issues]]

### Documentation

 * Manual for stable release 2.1: [HTML](http://pythonhosted.org/PyInstaller/), [PDF](http://sourceforge.net/projects/pyinstaller/files/2.1/Manual.pdf/download)
 * Manual for development version: [HTML](http://htmlpreview.github.io/?https://github.com/pyinstaller/pyinstaller/blob/python3/doc/Manual.html), [PDF](https://github.com/pyinstaller/pyinstaller/blob/python3/doc/Manual.pdf?raw=true)
 * See the list of [[Supported Packages]]
 * Read our [[FAQ]] and have a look at the [[Recipes]]
 * If your packed application does not run as expected, please read [[If Things Go Wrong]]

### Downloads
The latest stable version is [PyInstaller 2.1](https://pypi.python.org/pypi/PyInstaller/2.1). See [Changelog](https://github.com/pyinstaller/pyinstaller/releases/tag/v2.1) for details.

**Please note:** The latest stable version (PyInstaller 2.1) only supports Python up to 2.7. For Python 3 please use the `python3` branch (see just below).

Install latest stable version by issuing the command
```bash
pip install pyinstaller #  only supports Python up to 2.7
```
or download directly from [PyPI page](https://pypi.python.org/pypi/PyInstaller/2.1).

To install the `python3` branch, which supports Python 2.7, 3.3 and 3.4 use
```
pip install https://github.com/pyinstaller/pyinstaller/archive/python3.zip
```

[Older (obsolete) packages](http://sourceforge.net/projects/pyinstaller/files/)

#### Development Version

branch | Python | ZIP | Github Branch
----|----|----|---
develop | 2.6 - 2.7 | [develop.zip](https://github.com/pyinstaller/pyinstaller/archive/develop.zip) | https://github.com/pyinstaller/pyinstaller
python3 | 2.7, 3.3 - 3.4 | [python3.zip](https://github.com/pyinstaller/pyinstaller/archive/python3.zip) | https://github.com/pyinstaller/pyinstaller/tree/python3