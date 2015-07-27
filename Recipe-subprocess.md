Calling `subprocess.popen` or one its its variants requires care when using Pyinstaller. The following function snippet provides workarounds for several common problems. Problems which this code solves:
* Windows:
  * `subprocess.popen` will pop up a command window by default when run from Pyinstaller with the `--noconsole` option.
  * Windows doesn't search the path by default.
  * Running this from the binary produced by Pyinstaller with the `--noconsole` option requires redirecting everything (stdin, stdout, stderr) to avoid an `OSError` exception: "[Error 6] the handle is invalid."
* Linux:
  * Add the path of the PyInstaller binary, so other programs in a multipackage Pyinstaller bundle will be found.

This code was based on an [Enki](https://github.com/bjones1/enki/blob/master/enki/lib/get_console_output.py) library.

```python
import subprocess
import os, os.path
import sys

# Determine if we're frozen with Pyinstaller or not.
if getattr(sys, 'frozen', False):
    isFrozen = True
else:
    isFrozen = False

# Create a set of arguments which make a ``subprocess.popen`` (and
# variants) call work with or without Pyinstaller, ``--noconsole`` or
# not, on Windows and Linux. Typical use::
#
#   subprocess.call(['program_to_run', 'arg_1'], **subprocess_args())
def subprocess_args():
    if hasattr(subprocess, 'STARTUPINFO'):  # windows only
        # On Windows, subprocess calls will pop up a command window by default
        # when run from Pyinstaller with the ``--noconsole`` option. Avoid this
        # distraction.
        si = subprocess.STARTUPINFO()
        si.dwFlags |= subprocess.STARTF_USESHOWWINDOW
        # Windows doesn't search the path by default. Pass it an environment so
        # it will.
        env = os.environ
    else:
        si = None
        if isFrozen and sys.platform.startswith('linux'):
            # Optional: prepend the path to the frozen executable, if other
            # utilities in a multipackage Pyinstaller bundle are there.
            env = {'PATH': os.path.dirname(sys.executable) + ':' + os.environ['PATH']}
        else:
            env = None

    # On Windows, running this from the binary produced by Pyinstaller
    # with the ``--noconsole`` option requires redirecting everything
    # (stdin, stdout, stderr) to avoid a OSError exception
    # "[Error 6] the handle is invalid."
    return {'stdin': subprocess.PIPE,
            'stderr': subprocess.PIPE,
            'stdout': subprocess.PIPE,
            'startupinfo': si,
            'env': env }

# A simple test routine. Compare this output when run by Python, Pyinstaller,
# and Pyinstaller ``--noconsole``.
if __name__ == '__main__':
    # Save the output from invoking Python to a text file. This is the only
    # option when running with ``--noconsole``.
    with open('out.txt', 'w') as f:
        try:
            p = subprocess.Popen(['python', '--help'],  **subprocess_args())
            stdout, stderr = p.communicate()
            f.write(stdout + stderr)
        except OSError as e:
            f.write('Failed: ' + str(e))
```