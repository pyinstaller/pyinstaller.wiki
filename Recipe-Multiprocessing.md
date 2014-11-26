## Required Changes to your code
When using the `multiprocessing` module, you **must** call
```python
multiprocessing.freeze_support()
```

straight after the `if __name__ == '__main__' line` of the main module. This change is sufficient for the default (--onedir) mode.

Please read the [Python library manual about multiprocessing.freeze_support](http://docs.python.org/library/multiprocessing.html#multiprocessing.freeze_support) for more information.

## Multiprocessing code fails when using a --onefile executable on Windows

NB: This problem is specific to Windows, which does not support `spawn()`. It does not occur on other (Posix) platforms like all flavors of Unix and Mac OS X.

For using python module _multiprocess_ on Windows, you need to extend your multiprocessing code as shown below. See [this thread](http://groups.google.com/group/pyinstaller/browse_thread/thread/92971b773203af57/0a2ac0a57ba7f3b0?hl=en#0a2ac0a57ba7f3b0) about the background and ticket https://github.com/pyinstaller/pyinstaller/issues/182 for more information.

This recipe requires PyInstaller 2.0 or later.

```python
import multiprocessing.forking
import os
import sys


class _Popen(multiprocessing.forking.Popen):
    def __init__(self, *args, **kw):
        if hasattr(sys, 'frozen'):
            # We have to set original _MEIPASS2 value from sys._MEIPASS
            # to get --onefile mode working.
            # Last character is stripped in C-loader. We have to add
            # '/' or '\\' at the end.
            os.putenv('_MEIPASS2', sys._MEIPASS + os.sep)
        try:
            super(_Popen, self).__init__(*args, **kw)
        finally:
            if hasattr(sys, 'frozen'):
                # On some platforms (e.g. AIX) 'os.unsetenv()' is not
                # available. In those cases we cannot delete the variable
                # but only set it to the empty string. The bootloader
                # can handle this case.
                if hasattr(os, 'unsetenv'):
                    os.unsetenv('_MEIPASS2')
                else:
                    os.putenv('_MEIPASS2', '')


class Process(multiprocessing.Process):
    _Popen = _Popen


class SendeventProcess(Process):
    def __init__(self, resultQueue):
        self.resultQueue = resultQueue

        multiprocessing.Process.__init__(self)
        self.start()

    def run(self):
        print 'SendeventProcess'
        self.resultQueue.put((1, 2))
        print 'SendeventProcess'


if __name__ == '__main__':
    # On Windows calling this function is necessary.
    if sys.platform.startswith('win'):
        multiprocessing.freeze_support()
    print 'main'
    resultQueue = multiprocessing.Queue()
    SendeventProcess(resultQueue)
    print 'main'
```

Console output of this code snippet should be similar to
```
main
main
SendeventProcess
SendeventProcess
```