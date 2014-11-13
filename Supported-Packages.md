# TODO format
This list tracks compatibility status of third-party packages with PyInstaller.

{{{
#!div style="width:45%; margin-left:2em; padding:0.5em; background-color:#EEEEEE; border: thin solid #CCCCCC;"
'''Most packages will work out of the box with !PyInstaller''', even if they are not listed here. This is especially true for pure Python packages and for packages not requiring additional files.
}}}

As for the packages in the '''Python standard library''' we only list the exceptions that don't work correctly; thus, if not listed, it works correctly.

This list is largely incomplete. You are encouraged to try anyway (and then report your results on the [[WikiStart#MailingList|mailing list]] so that we can update this list!). If you find a mistake or want to do some additions, please write to the mailing list. 

<table>
<tr><th>Name</th><th>Status</th><th>Notes</th></tr>
<tr><td>babel</td><td>OK</td><td></td></tr>
<tr><td></td><td></td>OK<td></td></tr>
<tr><td></td><td></td>OK<td></td></tr>
<tr><td></td><td></td>OK<td></td></tr>
<tr><td></td><td></td>OK<td></td></tr>
<tr><td></td><td></td>OK<td></td></tr>
</table>

|| babel     || [[span('''OK''', style=background:palegreen)]] || Fully supported, including "localedata" external data files (automatically handled). ||
|| chardet   || [[span('''OK''', style=background:palegreen)]] || ||
|| ctypes    || [[span('''OK''', style=background:palegreen)]] || Features/CtypesDependencySupport in !PyInstaller 1.4+ ||
|| cx_Oracle || [[span('''OK''', style=background:palegreen)]] || ||
|| Django    || [[span('''OK''', style=background:palegreen)]] || Preliminar support, see Recipe/DjangoApplication for howto ||
|| docutils || '''OK''' || development branch ||
|| !ElementTree || [[span('''OK''', style=background:palegreen)]] || ||
|| Filelike  || [[span('''OK''', style=background:palegreen)]] || ||
|| gadfly    || [[span('''OK''', style=background:palegreen)]] || ||
|| Greenlet  || [[span('''OK''', style=background:palegreen)]] || ||
|| idlelib || '''OK''' || development branch ||
|| inspyred || '''OK''' || development branch ||
|| IPython || '''OK''' || development branch ||
|| lxml      || [[span('''OK''', style=background:palegreen)]] || ||
|| Mako      || [[span('''OK''', style=background:palegreen)]] || ||
|| Matplotlib || [[span('''OK''', style=background:palegreen)]] || Fully supported, including external data files (automatically packaged by !PyInstaller). ||
|| numpy     || [[span('''OK''', style=background:palegreen)]] || ||
|| paste     || [[span('''OK''', style=background:palegreen)]] || ||
|| PIL       || [[span('''OK''', style=background:palegreen)]] || ||
|| psycopg2  || [[span('''OK''', style=background:palegreen)]] || ||
|| pyenchant || [[span('''OK''', style=background:palegreen)]] || Windows only for now. ||
|| pyexpat   || [[span('''OK''', style=background:palegreen)]] || ||
|| !PyGame    || '''OK''' || ||
|| pygments  || [[span('''OK''', style=background:palegreen)]] || ||
|| PyGTK+    || [[span('''OK''', style=background:palegreen)]] || see #14 for how to include themes ||
|| pyodbc    || [[span('''OK''', style=background:palegreen)]] || ||
|| PyOpenGL 2.x || [[span('''OK''', style=background:palegreen)]] ||  ||
|| PyOpenGL 3.x || [[span('''OK''', style=background:palegreen)]] || Works correctly since 3.0 rc1 ||
|| !PyQt 3   || [[span('''OK''', style=background:palegreen)]] || ||
|| !PyQt 4   || [[span('''OK''', style=background:palegreen)]] || Full support, including plugins (they are automatically handled by !PyInstaller). Open bug reports: #159, #363, #374, #376. See also wiki:Recipe/PyQtChangeApiVersion. See [http://tech.xster.net/tips/deploy-pyqt-applications-on-mac-os-x-with-pyinstaller/ deploy pyqt app on Mac with pyinstaller]. ||
|| !PyQwt 5  || [[span('''OK''', style=background:palegreen)]] || Automatically detects the correct numeric library it has been compiled with. ||
|| !PySerial || [[span('''OK''', style=background:palegreen)]] || ||
|| [http://pythonnet.sourceforge.net/ Python for .NET] || [[span('''OK''', style=background:palegreen)]] || Reported to work correctly in 2.0. ||
|| !PySide   || [[span('''OK''', style=background:palegreen)]] || simply follow current reccomendations for PyQt4 and for including images (toolbar icons etc..) be sure to create a qt resource file and generate a .py file from that using pyside-rcc.exe ||
|| pandas || [[span('''OK''', style=background:palegreen)]] || ||
|| pytz || '''OK''' || development branch ||
|| pywin32 || '''OK''' || ||
|| pywinauto  || [[span('''OK''', style=background:palegreen)]] || ||
|| pywintypes || [[span('''OK''', style=background:palegreen)]] || ||
|| SciPy || '''OK''' || development branch ||
|| setuptools || [[span('''OK''', style=background:palegreen)]] || ||
|| SIP        || [[span('''OK''', style=background:palegreen)]] || ||
|| sphinx || '''OK''' || development branch ||
|| SQLAlchemy || [[span('''OK''', style=background:palegreen)]] || ||
|| wxPython   || [[span('''OK''', style=background:palegreen)]] || Remember to use windowed mode to get correct theming. ||