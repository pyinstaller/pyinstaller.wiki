## TODO review and format
== If Things Go Wrong ==

There are different areas of typical problems which can occur when using !PyInstaller. For fixing problems in your application,
it is ''critical'' to understand this.

 1. Some required modules, shared libs or data files are not frozen (packaged, bundled) into the resulting exec. This kind of problems are to
    be solved within the "freeze" phase by

     - using `hiddenimport` in the `.spec`-file. (this is new feature in current development branch)
     - collecting files or modules within the `.spec`-file
     - implementing a new hook (or fixing an existing one)
     - fixing a bug in !PyInstaller.

    To check if all your files are frozen, use `utils/Archiveviewer.py`. See
    [wiki:HowtoReportBugs#Beforesubmittingareport:Makesureeverythingispackaged Make sure everything is packaged] for more information.

 2. You application can not import some module, list modules, find data files, etc. This kind of problems has to be solved within our
    application by:

     - adapting your application to be frozen (see the manual)
     - If generic parts of your application are effected (e.g. commonly used packages like Tkinter, GTK, QT), adding a
       runtime-hook will help others users

Prior to solving "Type 2" problems, yo need to ensure there are no "Type 1" problems. You first of all you need to find out which
type of problem you are facing. See [wiki:HowtoReportBugs#Beforesubmittingareport] for how to do this.

Please note: If your application is complex, there may be several "Type 1" and several "Type 2" problems.
[[BR]][[BR]]

 1. '''!PyInstaller crashes when packaging my program''' [[BR]] Please try the development version ([https://github.com/pyinstaller/pyinstaller/zipball/develop zip], [https://github.com/pyinstaller/pyinstaller/tarball/develop tar.gz]) first. If even this version does not work, it looks like a bug. Please have a look at HowtoReportBugs, which will help us a lot on solving the problem.

 2. '''I get an !ImportError when running the packaged version. What should I do?'''  [[BR]] Please make sure, all modules required by you application are packaged. See [wiki:HowtoReportBugs#Beforesubmittingareport:Makesureeverythingispackaged Make sure everything is packaged] for more information.

 3. '''My program crashes when running the packaged version. What should I do?'''  [[BR]]  Please make sure, all data files required by you application are packaged. See [wiki:HowtoReportBugs#Beforesubmittingareport:Makesureeverythingispackaged Make sure everything is packaged] for more information.

 4. '''I made it work by implementing a hook. Do you want it?'''  [[BR]] Yes, we'll happily integrate any hook which may be of interest for others. Please [/newticket open a ticket] and attach the hook.
