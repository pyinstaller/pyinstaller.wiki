# TODO format
This list tracks compatibility status of third-party packages with PyInstaller.

**Most packages will work out of the box with PyInstaller.**

This is especially true for pure Python packages and for packages not requiring additional files.

As for the packages in the **Python standard library** we only list the exceptions that don't work correctly; thus, if not listed, it works correctly.

This list is largely incomplete. You are encouraged to try anyway. If you find a mistake or want to do some additions, please edit this table or write to [the mailing list](Community#mailing-list).

<table>
<tr><th>Name</th><th>Status</th><th>Notes</th></tr>
<tr><td>babel</td><td>OK</td><td>Fully supported, including "localedata" external data files (automatically handled).</td></tr>
<tr><td>chardet</td><td>OK</td><td></td></tr>
<tr><td>ctypes</td><td>OK</td><td>Features/CtypesDependencySupport in PyInstaller 1.4+</td></tr>
<tr><td>cx_Oracle</td><td>OK</td><td></td></tr>
<tr><td>Django</td><td>OK</td><td>see [[Recipe Executable From Django]]</td></tr>
<tr><td>docutils</td><td>OK</td><td></td></tr>
<tr><td>ElementTree</td><td>OK</td><td></td></tr>
<tr><td>Filelike</td><td>OK</td><td></td></tr>
<tr><td>gadfly</td><td>OK</td><td></td></tr>
<tr><td>Greenlet</td><td>OK</td><td></td></tr>
<tr><td>idlelib</td><td>OK</td><td></td></tr>
<tr><td>inspyred</td><td>OK</td><td></td></tr>
<tr><td>IPython</td><td>OK</td><td></td></tr>
<tr><td>lxml</td><td>OK</td><td></td></tr>
<tr><td>Mako</td><td>OK</td><td></td></tr>
<tr><td>matplotlib</td><td>OK</td><td>Fully supported, including external data files (automatically packaged by PyInstaller).</td></tr>
<tr><td>numpy</td><td>OK</td><td></td></tr>
<tr><td>paste</td><td>OK</td><td></td></tr>
<tr><td>Pillow</td><td>OK</td><td></td></tr>
<tr><td>psycopg2</td><td>OK</td><td></td></tr>
<tr><td>pyenchant</td><td>OK</td><td>Windows only</td></tr>
<tr><td>pyexpat</td><td>OK</td><td></td></tr>
<tr><td>PyGame</td><td>OK</td><td></td></tr>
<tr><td>pygments</td><td>OK</td><td></td></tr>
<tr><td>PyGTK</td><td>OK</td><td></td></tr>
<tr><td>pyodbc</td><td>OK</td><td></td></tr>
<tr><td>PyOpenGL 2.x</td><td>OK</td><td></td></tr>
<tr><td>PyOpenGL 3.x</td><td>OK</td><td></td></tr>
<tr><td>PyQt4</td><td>OK</td><td>Full support, including plugins. See [[Recipe PyQt4 API Version]]</td></tr>
<tr><td>PyQt5</td><td>OK</td><td>Full support, including plugins.</td></tr>
<tr><td>PyQwt 5</td><td>OK</td><td></td></tr>
<tr><td>PySerial</td><td>OK</td><td></td></tr>
<tr><td>[Python for .NET](http://pythonnet.sourceforge.net/)</td><td>OK</td><td>Reported to work correctly with 2.0.</td></tr>
<tr><td>PySide</td><td>partial</td><td>Qt plugins are not handled.</td></tr>
<tr><td>pandas</td><td>OK</td><td></td></tr>
<tr><td>PyWin32</td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>
<tr><td></td><td>OK</td><td></td></tr>

</table>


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