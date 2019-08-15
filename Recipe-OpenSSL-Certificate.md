### OpenSSL Certificate on Mac OS X
On Mac OS X only Apple's OpenSSL can access the certificates stored in the Keychain. If you use [Macports](https://www.macports.org/) or [Homebrew](http://brew.sh/) to install python you don't get any certificates by default and have to install either curl-ca-bundle or certsync. Thus when bundling a program that requires using the python ssl library for certificate verification it will always fail unless the certificates are bundled with the program.

This is based on pull request [#1411](https://github.com/pyinstaller/pyinstaller/pull/1411).

Put the following snippet into you .spec file (it collects certificates):
```python
from PyInstaller.utils.hooks import exec_statement
cert_datas = exec_statement("""
    import ssl
    print(ssl.get_default_verify_paths().cafile)""").strip().split()
cert_datas = [(f, 'lib') for f in cert_datas]
```
Add the certificate files to the `Analysis` (use argument datas):
```python
a = Analysis(['script.py'],
             pathex=[],
             binaries=None,
             datas=cert_datas,
             ...)
```
Now add at the top of your main script the following code (it tells Python where to look for certificates).
```python
import sys
import os

if getattr(sys, 'frozen', False):
    os.environ['SSL_CERT_FILE'] = os.path.join(sys._MEIPASS, 'lib', 'cert.pem')
```

### `SSL_CERT_FILE` will be changed if Certificate not found when using `certifi`
Since PyInstaller 3.5, there is a runtime hook for `certifi`. If you are using `certifi` in your codebase, `SSL_CERT_FILE` will be updated if cafile could not find by `ssl`. Please check https://github.com/pyinstaller/pyinstaller/pull/3952. If this behavior conflicts with your code, you should reset `SSL_CERT_FILE` in program start.