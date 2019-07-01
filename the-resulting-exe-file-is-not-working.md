 I used python 3.7 with Anaconda 3.5 to write Gui script with matplotlib.pyplot but when i used pyinstaller 3.5 to excute this code, the executed file didn't work and I got this message:
E:\Data\done\20170510\dist\testexe>testexe.exe
Traceback (most recent call last):
  File "site-packages\PyInstaller\loader\rthooks\pyi_rth_multiprocessing.py", line 7, in <module>
  File "c:\python36\lib\site-packages\PyInstaller\loader\pyimod03_importers.py", line 627, in exec_module
    exec(bytecode, module.__dict__)
  File "multiprocessing.py", line 11, in <module>
ImportError: cannot import name 'Process'
[15380] Failed to execute script pyi_rth_multiprocessing

as this is my script:

import tkinter
from tkinter import ttk, StringVar
from tkinter.filedialog import askopenfilename
import numpy as np
import matplotlib.figure as mf
import matplotlib.backends.backend_tkagg as mb
class GUI:

    def __init__(self, window): 
        # 'StringVar()' is used to get the instance of input field
        self.input_text = StringVar()
        self.input_text1 = StringVar()
        self.path = ''
        self.path1 = ''

        window.title("Request Notifier")
#        window.resizable(0, 0) # this prevents from resizing the window
#        window.geometry("700x300")

        ttk.Button(window, text = "Users File", command = lambda: self.set_path_users_field()).grid(row = 0, ipadx=5, ipady=15) # this is placed in 0 0
        ttk.Entry(window, textvariable = self.input_text, width = 70).grid( row = 0, column = 1, ipadx=1, ipady=1) # this is placed in 0 1

        ttk.Button(window, text = "Enova File", command = lambda: self.set_path_Enova_field()).grid(row = 1, ipadx=5, ipady=15) # this is placed in 0 0
        ttk.Entry(window, textvariable = self.input_text1, width = 70).grid( row = 1, column = 1, ipadx=1, ipady=1) # this is placed in 0 1

#        ttk.Button(window, text = "Send Notifications").grid(row = 2, ipadx=5, ipady=15) # this is placed in 0 0
#        tkinter.Button(window, text='OK', command=root.destroy).grid(row = 2, ipadx=5, ipady=15) # this is placed in 0 0
    def set_path_users_field(self):
        self.path = askopenfilename() 
        self.input_text.set(self.path)

    def set_path_Enova_field(self):
        self.path1 = askopenfilename()
        self.input_text1.set(self.path1)

    def get_user_path(self): 
        """ Function provides the Users full file path."""
        return self.path

    def get_enova_path1(self):
        """Function provides the Enova full file path."""
        a=self.input_text1.get()
        return a
    def plot (self):
        print('A7A')
        x=np.array ([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
        print(x)
        v= np.array ([16,16.31925,17.6394,16.003,17.2861,17.3131,19.1259,18.9694,22.0003,22.81226])
        p= np.array ([16.23697,     17.31653,     17.22094,     17.68631,     17.73641 ,    18.6368, 19.32125,     19.31756 ,    21.20247  ,   22.41444   ,  22.11718  ,   22.12453])
#
        fig = mf.Figure(figsize=(10,10))
        a = fig.add_subplot(111)
        a.scatter(v,x,color='red')
        a.plot(p, range(2 +max(x)),color='blue')
        a.invert_yaxis()
##
        a.set_title ("Estimation Grid", fontsize=16)
        a.set_ylabel("Y", fontsize=14)
        a.set_xlabel("X", fontsize=14)
#
        self.canvas = mb.FigureCanvasTkAgg(fig)
        self.canvas.get_tk_widget().grid(row = 7, columnspan=7,padx=2, pady=2)
        self.canvas.draw()
        return fig

window = tkinter.Tk()
gui = GUI(window)
def prints():
    print(gui.path, '\n', gui.path1) 
ttk.Button(window, text = "Send Notifications", command=prints).grid(row = 2, ipadx=5, ipady=15) # this is placed in 0 0
ttk.Button(window, text = "Plot", command=gui.plot).grid(row = 3, ipadx=5, ipady=15) # this is placed in 0 0

window.mainloop()

This is run executed steps:
E:\Data\done\20170510>pyinstaller testexe.py
100 INFO: PyInstaller: 3.5.dev0+5d872d3ee
101 INFO: Python: 3.6.3
101 INFO: Platform: Windows-10-10.0.17134-SP0
102 INFO: wrote E:\Data\done\20170510\testexe.spec
107 INFO: UPX is not available.
108 INFO: Extending PYTHONPATH with paths
['E:\\Data\\done\\20170510', 'E:\\Data\\done\\20170510']
108 INFO: checking Analysis
173 INFO: Building because E:\Data\done\20170510\testexe.py changed
173 INFO: Initializing module dependency graph...
177 INFO: Initializing module graph hooks...
180 INFO: Analyzing base_library.zip ...
4299 INFO: running Analysis Analysis-00.toc
4321 INFO: Adding Microsoft.Windows.Common-Controls to dependent assemblies of final executable
  required by c:\python36\python.exe
7405 INFO: Caching module hooks...
7447 INFO: Analyzing E:\Data\done\20170510\testexe.py
8187 INFO: Processing pre-find module path hook   distutils
8981 INFO: Processing pre-find module path hook   site
8982 INFO: site: retargeting to fake-dir 'c:\\python36\\lib\\site-packages\\PyInstaller\\fake-modules'
11447 INFO: Processing pre-safe import module hook   setuptools.extern.six.moves
15064 INFO: Processing pre-safe import module hook   six.moves
19026 INFO: Loading module hooks...
19026 INFO: Loading module hook "hook-distutils.py"...
19028 INFO: Loading module hook "hook-encodings.py"...
19386 INFO: Loading module hook "hook-lib2to3.py"...
19397 INFO: Loading module hook "hook-matplotlib.backends.py"...
20335 INFO:   Matplotlib backend "GTK": ignored
    Gtk* backend requires pygtk to be installed.
21102 INFO:   Matplotlib backend "GTKAgg": ignored
    Gtk* backend requires pygtk to be installed.
21617 INFO:   Matplotlib backend "GTKCairo": ignored
    No module named 'gtk'
22245 INFO:   Matplotlib backend "MacOSX": ignored
    cannot import name '_macosx'
22885 INFO:   Matplotlib backend "Qt4Agg": ignored
    Matplotlib qt-based backends require an external PyQt4, PyQt5,
PySide or PySide2 package to be installed, but it was not found.
23530 INFO:   Matplotlib backend "Qt5Agg": ignored
    Matplotlib qt-based backends require an external PyQt4, PyQt5,
PySide or PySide2 package to be installed, but it was not found.
24221 INFO:   Matplotlib backend "TkAgg": added
24852 INFO:   Matplotlib backend "WX": ignored
    Matplotlib backend_wx and backend_wxagg require wxPython >=2.8.12
25495 INFO:   Matplotlib backend "WXAgg": ignored
    Matplotlib backend_wx and backend_wxagg require wxPython >=2.8.12
26027 INFO:   Matplotlib backend "GTK3Cairo": ignored
    Cairo backend requires that cairocffi or pycairo is installed.
26678 INFO:   Matplotlib backend "GTK3Agg": ignored
    Gtk3 backend requires pygobject to be installed.
27213 INFO:   Matplotlib backend "WebAgg": ignored
    Traceback (most recent call last):
  File "c:\python36\lib\site-packages\matplotlib\backends\backend_webagg.py", line 29, in <module>
    import tornado
ModuleNotFoundError: No module named 'tornado'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<string>", line 12, in <module>
  File "c:\python36\lib\site-packages\matplotlib\backends\backend_webagg.py", line 31, in <module>
    raise RuntimeError("The WebAgg backend requires Tornado.")
RuntimeError: The WebAgg backend requires Tornado.
27741 INFO:   Matplotlib backend "nbAgg": ignored
    No module named 'tornado'
28390 INFO:   Matplotlib backend "agg": added
28913 INFO:   Matplotlib backend "cairo": ignored
    Cairo backend requires that cairocffi or pycairo is installed.
29436 INFO:   Matplotlib backend "gdk": ignored
    No module named 'gobject'
30085 INFO:   Matplotlib backend "pdf": added
31870 INFO:   Matplotlib backend "pgf": added
32474 INFO:   Matplotlib backend "ps": added
33084 INFO:   Matplotlib backend "svg": added
33704 INFO:   Matplotlib backend "template": added
33800 INFO: Loading module hook "hook-matplotlib.py"...
34184 INFO: Loading module hook "hook-numpy.core.py"...
34247 INFO: Loading module hook "hook-numpy.py"...
34248 INFO: Loading module hook "hook-PIL.Image.py"...
34760 INFO: Loading module hook "hook-PIL.py"...
34762 INFO: Excluding import 'PyQt5'
34764 INFO:   Removing import of PyQt5 from module PIL.ImageQt
34765 INFO: Excluding import 'tkinter'
34767 INFO:   Removing import of tkinter from module PIL.ImageTk
34768 INFO: Excluding import 'PySide'
34769 INFO:   Removing import of PySide from module PIL.ImageQt
34770 INFO: Excluding import 'PyQt4'
34773 INFO:   Removing import of PyQt4 from module PIL.ImageQt
34774 INFO: Import to be excluded not found: 'FixTk'
34774 INFO: Loading module hook "hook-PIL.SpiderImagePlugin.py"...
34776 INFO: Excluding import 'tkinter'
34777 INFO: Import to be excluded not found: 'FixTk'
34777 INFO: Loading module hook "hook-pkg_resources.py"...
35536 INFO: Processing pre-safe import module hook   win32com
Traceback (most recent call last):
  File "<string>", line 2, in <module>
ModuleNotFoundError: No module named 'win32com'
35658 INFO: Processing pre-safe import module hook   win32com
Traceback (most recent call last):
  File "<string>", line 2, in <module>
ModuleNotFoundError: No module named 'win32com'
35791 INFO: Loading module hook "hook-pycparser.py"...
35792 INFO: Loading module hook "hook-pydoc.py"...
35793 INFO: Loading module hook "hook-pytz.py"...
35896 INFO: Loading module hook "hook-scipy.py"...
35904 INFO: Loading module hook "hook-setuptools.py"...
36712 INFO: Loading module hook "hook-sysconfig.py"...
36714 INFO: Loading module hook "hook-xml.dom.domreg.py"...
36715 INFO: Loading module hook "hook-xml.py"...
36716 INFO: Loading module hook "hook-_tkinter.py"...
37258 INFO: checking Tree
37413 INFO: checking Tree
37490 INFO: Looking for ctypes DLLs
37527 INFO: Analyzing run-time hooks ...
37534 INFO: Including run-time hook 'pyi_rth_pkgres.py'
37536 INFO: Including run-time hook 'pyi_rth_multiprocessing.py'
37540 INFO: Including run-time hook 'pyi_rth_mplconfig.py'
37542 INFO: Including run-time hook 'pyi_rth_mpldata.py'
37543 INFO: Including run-time hook 'pyi_rth__tkinter.py'
37559 INFO: Looking for dynamic libraries
62994 INFO: Looking for eggs
62995 INFO: Using Python library c:\python36\python36.dll
62996 INFO: Found binding redirects:
[]
63008 INFO: Warnings written to E:\Data\done\20170510\build\testexe\warn-testexe.txt
63159 INFO: Graph cross-reference written to E:\Data\done\20170510\build\testexe\xref-testexe.html
63227 INFO: checking PYZ
63243 INFO: Building because toc changed
63243 INFO: Building PYZ (ZlibArchive) E:\Data\done\20170510\build\testexe\PYZ-00.pyz
65107 INFO: Building PYZ (ZlibArchive) E:\Data\done\20170510\build\testexe\PYZ-00.pyz completed successfully.
65129 INFO: checking PKG
65137 INFO: Building because toc changed
65137 INFO: Building PKG (CArchive) PKG-00.pkg
65191 INFO: Building PKG (CArchive) PKG-00.pkg completed successfully.
65193 INFO: Bootloader c:\python36\lib\site-packages\PyInstaller\bootloader\Windows-32bit\run.exe
65193 INFO: checking EXE
65206 INFO: Building because toc changed
65206 INFO: Building EXE from EXE-00.toc
65208 INFO: Appending archive to EXE E:\Data\done\20170510\build\testexe\testexe.exe
65215 INFO: Building EXE from EXE-00.toc completed successfully.
65221 INFO: checking COLLECT
WARNING: The output directory "E:\Data\done\20170510\dist\testexe" and ALL ITS CONTENTS will be REMOVED! Continue? (y/n)y
68921 INFO: Removing dir E:\Data\done\20170510\dist\testexe
69487 INFO: Building COLLECT COLLECT-00.toc
77467 INFO: Building COLLECT COLLECT-00.toc completed successfully.