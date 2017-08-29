## Basics

Our git repository is at github: https://github.com/pyinstaller/pyinstaller

* **branch** `master`<br/>We consider `origin/master` to be the main branch where the source code of HEAD always reflects a **production-ready state**.

* **branch** `develop`<br/>We consider `origin/develop` to be the main branch where the source code of HEAD always reflects a state with the latest delivered **development changes for the next release**. Some would call this the “integration branch”.<br/>This is where any automatic nightly builds are built from.

Please read [[Development Workflow]] and [[Development Commit Messages]].

More information to come here.

## Guidelines for commits

* **Commit often and in logical chunks**<br/>A commit should be one (and just one) logical unit. It  should be something that someone might want to patch or revert in its entirety, and never piecewise. If it could be useful in pieces, make separate commits.

* **Write meaningful commit messages.**<br/> Using atomic commits will result in short, clear, and concise commit messages. Non-atomic commits make for awful run-on commit messages.

* Try to make small patches (i.e. work in consistent increments).

* Separate changes that affect functionality from those that just affect code layout, indendation, whitespace, filenames etc. This means that when looking at patches later, we don't have to wade through loads of non-functional changes to get to the important parts of the patch.

* Especially don't mix different types of change, and put a standard prefix for each type of change to identify it in your commit message.

* Restrict all whitespace changes to a specific type and document as such.

* Restrict refactorings (that should not change functionality) to their own commit (and document).

* Restrict functionality changes (bug fix or new feature) to their own changelists (and document).

* If possible, commit often. This helps to avoid conflicts.

* Only push when your tree passes validation: see TestingPatches.

* Discuss anything you think might be controversial before pushing it.

## pyenv and PyInstaller

* clone pyenv repository `$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv`
* clone virtualenv plugin `$ git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv`
* add to `.bashrc` or `.zshrc`:
```
# Add 'pyenv' to PATH.
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"

# Enable shims and autocompletion for pyenv.
eval "$(pyenv init -)"
# Load pyenv-virtualenv automatically by adding
# # the following to ~/.zshrc:
#
eval "$(pyenv virtualenv-init -)"
```
* Install python version with shared libpython (necessary for PyInstaller to work)
```
$ env PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 3.5.0
```
* virtualenv `$ pyenv virtualenv 3.5.0 venvname`
* activate virtualenv `$ pyenv activate venvname`
* deactivate virtualenv `$ pyenv deactivate`

## Other Development Documentation

* [[Community]]
* [[How to Contribute]]
* [[Development Commit Messages]]
* [[Development Release]]
* [[Development Workflow]]

## Useful Links

---

### Python
 * [PEP 273 -- Import Modules from Zip Archives](http://www.python.org/dev/peps/pep-0273/)
 * [PEP 302 -- New Import Hooks](http://www.python.org/dev/peps/pep-0302/)
 * [Porting to Python 3](http://lucumr.pocoo.org/2013/5/21/porting-to-python-3-redux/)
 * [Example of New Import Hooks Usage](http://code.activestate.com/recipes/473888-lazy-module-imports/)
 * [Unofficial Windows Binaries for Python Extension Packages](http://www.lfd.uci.edu/~gohlke/pythonlibs/)
 * [Hidden Features of Python](http://stackoverflow.com/questions/101268/hidden-features-of-python)
 * [Introduction to pip and virtualenv](http://dabapps.com/blog/introduction-to-pip-and-virtualenv-python/)
 * [pythonz: a Python installation manager](https://github.com/saghul/pythonz/)

#### Python Distributions
* [ActivePython](http://www.activestate.com/activepython)
* [Anaconda](http://continuum.io/)
* [Enthought Canopy](https://store.enthought.com/)
* [Python(x,y)](https://python-xy.github.io/)the scientific Python distribution
* [WinPython](https://winpython.github.io/)
* [Pyzo](http://www.pyzo.org/)

---

### C/C++
* [Python/C API Reference Manual](http://docs.python.org/c-api/index.html)
* [Crossplatform filepath naming](http://www.gamedev.net/topic/628734-cross-platform-filepath-naming-conventions/)
* [wchar_t on Win/Lin/Osx](http://www.firstobject.com/wchar_t-string-on-linux-osx-windows.htm)
* [How to use VS C++ GetEnvironmentVariable](http://stackoverflow.com/questions/4130180/how-to-use-vs-c-getenvironmentvariable-as-cleanly-as-possible)
* [What is LPCSTR, LPCTSTR and LPTSTR](http://stackoverflow.com/questions/321413/lpcstr-lpctstr-and-lptstr)
* [Shell Path Handling Functions win32](http://msdn.microsoft.com/en-us/library/windows/desktop/bb773559%28v=vs.85%29.aspx)
* [Test macros like _POSIX_C_SOURCE, _GNU_SOURCE, _XOPEN_SOURCE](http://man.he.net/man7/feature_test_macros)

---

### Operating Systems

#### General
* [Dynamic Loading of Libraries](https://en.wikipedia.org/wiki/Dynamic_loading)

---

#### Windows
* [Windows 7 Kernel Architecture Changes - api-ms-win-core files](http://www.nirsoft.net/articles/windows_7_kernel_architecture_changes.html)
* [Activation Contexts](http://msdn.microsoft.com/en-us/library/windows/desktop/aa374153(v=vs.85).aspx)
* [Windows GCC (MinGW) binaries for Python developers](https://github.com/develersrl/gccwinbinaries) - ease Python extension compilation with gcc on Windows.

##### Temporary Files
* [Creating temporary files on win32 part 1](http://www.zachburlingame.com/2011/06/creating-temporary-files-on-win32-in-c-part-1/)
* [Creating temporary files on win32 part 2](http://www.zachburlingame.com/2011/06/creating-temporary-files-on-win32-in-c-part-2/)
* [Unique temporary directory in c on Win](http://stackoverflow.com/questions/6287475/creating-a-unique-temporary-directory-from-pure-c-in-windows)

##### Side-by-side assembly
* [Side-by-side assembly on wikipedia](https://en.wikipedia.org/wiki/Side-by-side_assembly)
* [SXS Activation Context --- Activate and Deactivate](http://blogs.msdn.com/b/junfeng/archive/2006/03/19/sxs-activation-context-activate-and-deactivate.aspx)
* [When to Use the Activation Context API](http://www.mazecomputer.com/sxs/help/sxsapi1.htm)
* [How to Use the Activation Context API](http://www.mazecomputer.com/sxs/help/sxsapi2.htm)
* [Manifest Embedding and Activation](http://www.gamedev.net/blog/802/entry-2154553-manifest-embedding-and-activation/)
* [Using Isolated Applications and Side-by-side Assemblies](http://msdn.microsoft.com/en-us/library/aa376616(v=vs.85).aspx)

---

#### Mac OS X
* [Dynamic Libraries, RPATH, and Mac OS](https://blogs.oracle.com/dipol/entry/dynamic_libraries_rpath_and_mac)
* [RPATH blog entry](https://code.google.com/p/sidelight/wiki/RpathSaver)
* [Building with shared libs](https://wiki.ucar.edu/display/dasg/Building+with+shared+libs)
* [Dynamic Library Usage Guidelines - Apple doc](https://developer.apple.com/library/mac/#documentation/DeveloperTools/Conceptual/DynamicLibraries/100-Articles/DynamicLibraryUsageGuidelines.html)
* [Linking on Darwin (OS X)](http://dev.lsstcorp.org/trac/wiki/LinkingDarwin)
* [Mac OS X linking, install names](http://www.mikeash.com/pyblog/friday-qa-2009-11-06-linking-and-install-names.html)
* [Mach-O File Format Reference](https://developer.apple.com/library/mac/#documentation/DeveloperTools/Conceptual/MachORuntime/Reference/reference.html)
* [visual Mach-O file browser - MachOView](http://sourceforge.net/projects/machoview/)
* [Some C++ Tips and Tricks for Mac OS X](https://developer.apple.com/library/mac/#technotes/tn2185/)

---

#### Solaris
* [Dynamic linker](http://bwachter.lart.info/solaris/solfaq.html)

---

## Other tools similar to PyInstaller
* [ptec](https://code.google.com/p/ptec/)
* [modulegraph](http://pypi.python.org/pypi/modulegraph/)
* [macholib](http://pypi.python.org/pypi/macholib/)
* [bbfreeze](http://pypi.python.org/pypi/bbfreeze)
* [py2app](http://pypi.python.org/pypi/py2app/)
* [py2exe](http://pypi.python.org/pypi/py2exe/)
* [cx-freeze](http://cx-freeze.sourceforge.net/)
* [Python for Android](https://github.com/kivy/python-for-android) - package python app for android, creates .apk file.