# Frequently asked questions.

## Features

1. **Can I use PyInstaller as a cross-compiler?**
    1. **Can I package Windows binaries while running under Linux?**<br/> No, this is not supported. Please use [Wine](http://www.winehq.org/) for this, PyInstaller runs fine in Wine. You may also want to have a look at [this thread in the mailinglist](http://groups.google.com/group/pyinstaller/browse_thread/thread/bdeab706503f067b/b87dd487528a5962). In version 1.4 we had build in some support for this, but it showed to work only half. It would require some Windows system on another partition and would only work for pure Python programs. As soon as you want a decent GUI (gtk, qt, wx), you would need to install Windows libraries anyhow. So it's _much_ easier to just use Wine.
    2. **Can I package Windows binaries while running under OS X?**<br/> No, this is not supported. Please try [Wine](http://www.winehq.org/) for this.
    3. **Can I package OS X binaries while running under Linux?**<br/> This is currently not possible at all. Sorry! If you want to help out, you are very welcome.

2. **Does PyInstaller build a real installer like NSIS or InstallShield?**<br/> No, despite its name (which has more to do with its historical roots), PyInstaller is used to transform a Python program into a native executable form which does not require existing Python installations to run. Building an installer program is totally outside the scope of PyInstaller.

3. **What file sizes can I expect for packaged binaries?**<br/>Here are a few examples for Windows apps built with onefile:  
`Python 2.7`, "hello world" app: 3.3MB  
`Python 3.4`, "hello world" app: 4.9MB  
`Python 2.7`, medium sized app using `PySide`, `numpy`, `PyOpenGL`, and others: 27.4MB  
`onefile` apps are pretty slim, since they can compress the python libraries. `onedir` apps can be 50-100% larger. 
Many Python packages conditionally import some other packages. So to achieve slim apps it is recommended create a `virtualenv` with only dependencies required by your app.


## License

1. **Can I use PyInstaller for my commercial, closed-source, Python application?**<br/> Yes.

2. **If I use PyInstaller for my commercial Python application, will I have to distribute my source code as well?**<br/> Absolutely not. You can ship the executables created with PyInstaller with whatever license you want.

3. **If I use PyInstaller for my commercial Python application, will I have to advertise/mention/display that PyInstaller is being used, for instance by quoting its copyright line?**<br/> Absolutely not. But we will love you if you do.

4. **I need to modify PyInstaller for my own needs. Can I do that?**<br/> Of course, PyInstaller is free software. This falls under the terms of the [GPL license](https://gnu.org/licenses/gpl-2.0.html): you can modify PyInstaller as you wish, but if you distribute your modifications (so-called _derived work_), you will have to do that under the GPL license. In short, you can't change the license of PyInstaller.

5. **Can I modify PyInstaller, use it for a commercial product, and never release nor distribute my modified version of PyInstaller?**<br/> Depends. PyInstaller source code is logically divided into two parts: one part is the builder itself, which constructs the executable. The other is the bootloader, which is embedded within the final executable. If you modify only the builder, then the answer is YES. If you modify also the bootloader, the answer is NO: in fact, by distributing the final product you are also distributing a binary version of the bootloader, so you are forced to release the source code for your modified version.
    * **How can I differentiate the bootloader from the builder?**<br/> Just read the file `COPYING.txt`. All bootloader related files are in directories `./bootloader/` and `./PyInstaller/loader`.

## Misc

1. **What about `.egg` files?**<br/> PyInstaller fully supports .egg files: they are bundled as-is. In one-dir mode, you will see them on the filesystem; in one-file mode, they will be unpacked within the temporary directory along with dynamic libraries. This is actually a workaround, but it is better than nothing, and makes sure that all .egg features (eg: entry points, pkg_resources, etc.) work correctly. Notice that PyInstaller **does** inspect .egg files at build-time and correctly looks for dependencies they have.

2. **What about [pkg_resources](http://peak.telecommunity.com/DevCenter/PkgResources)?**<br/> `pkg_resources` is currently not supported by PyInstaller. This means that an application using a library which uses the the `pkg_resources` API will probably not work out of the box. The only situation in which it works is when it's being used on .egg files (see above). For details follow [issue #183](https://github.com/pyinstaller/pyinstaller/issues/183).

3. **If I make an executable with Pyinstaller, is it still possible to import new things that are on the `PYTHONPATH`?**<br/>
No and yes. `PYTHONPATH` is ignored, but you could evaluate it yourself and add the paths to sys.path. This is strongly discouraged, though, as it may lead to conflicts and thus problems which are very hard to track down.

4. **If I make an executable with Pyinstaller, how can I run another Python script?**<br/>
*Q: I have created an executable with Pyinstaller. My program tries to run another Python script using `subprocess.Popen(['python', 'myscript.py'])` (or something like that). When I run the executable on a machine where python is not installed, I get an error like "command python is not recognised".*<br/>
A: You can not run an external Python script, as PyInstaller does not provide a `python` executable. You have some options to work around this: a) make an executable out of the other script, too, b) install Python on the target machine (in which case PyInstaller would be some kind of superfluous), c) import the other script as a module and run the functionality from the first script, or d) `fork` your program and import and run the other script in the forked process.

## GNU/Linux

1. **Under Linux, I get runtime dynamic linker errors, related to libc. What should I do?**<br/> The executable that PyInstaller builds is not fully static, in that it still depends on the system libc. Under Linux, the ABI of GLIBC is backward compatible, but not forward compatible. So if you link against a newer GLIBC, you can't run the resulting executable on an older system. The supplied binary bootloader should work with older GLIBC. However, the `libpython.so` and other dynamic libraries still depends on the newer GLIBC. The solution is to compile the Python interpreter with its modules (and also probably bootloader) on the _oldest_ system you have around, so that it gets linked with the oldest version of GLIBC.

    Another solution is to use a tool like [StaticX](https://github.com/JonathonReinhart/staticx/) to create a fully-static bundled version of your PyInstaller application. StaticX bundles all dependencies, including libc and `ld.so`. (Python code :arrow_right: PyInstaller :arrow_right: StaticX :arrow_right: Fully-static application) 

2. **Can I use PyInstaller with other Python distributions?**<br/> The primary development and testing of PyInstaller is focused on official Python releases available from [Python website](http://python.org/) . Other Python distributions like [ActivePython](http://www.activestate.com/activepython), [Anaconda](http://continuum.io/), [Enthought Canopy](https://store.enthought.com/), [Python(x,y)](https://python-xy.github.io/), [WinPython](https://winpython.github.io/) or [Pyzo](http://www.pyzo.org/) **may or may not** work.

3. **How to get recent Python environment working on old Linux distribution?**<br/> The issue is that Python and its modules has to be compiled against older GLIBC. Another issue is that you probably want to use latest Python features and on old Linux distributions there is only available really old Python version (e.g. on Centos 5 is available Python 2.4). The following tools could help you to set up environment with recent Python on old Linux distribution:
   * _Linux in Linux_ like [Gentoo Prefix](http://www.gentoo.org/proj/en/gentoo-alt/prefix/)
   * Other Python distributions like [ActivePython](http://www.activestate.com/activepython), [Anaconda](http://continuum.io/), [Enthought Canopy](https://store.enthought.com/) or [Pyzo](http://www.pyzo.org/).
   * [pyenv](https://github.com/yyuu/pyenv)
     * you would need to specify `PYTHON_CONFIGURE_OPTS="--enable-shared"` when building a Python version for PyInstaller

## Mac OS X

1. **How to set up manageable Python environment on Mac OS X?**<br/> Mac OS X does not have any package management system like it is in many Linux distributions. To manually compile all libraries you need for application is a pain. To ease this process you could try any of the following package management system for Mac OS X:
   * [MacPorts](https://www.macports.org/)
   * [Homebrew](http://mxcl.github.com/homebrew/)
   * [pyenv] (https://github.com/yyuu/pyenv)
     * you would need to specify `PYTHON_CONFIGURE_OPTS="--enable-shared"` when building a Python version for PyInstaller

2. **Created binary does not work on Mac OS X and I get message like**<br/>`This program needs access to the screen. Please run with 'pythonw', not 'python', and only when you are logged in on the main display of your Mac.`<br/>This happens when you develop a GUI application for Mac. For GUI applications you need to use the precompiled bootloader linked with graphical Mac OS Xlibraries. You could do that with option `--windowed`.

3. **How to create application bundle (.app) on Mac OS X?**<br/> The .app bundle is created automatically with the `--windowed` option.

### Recipes

[[Recipes]]