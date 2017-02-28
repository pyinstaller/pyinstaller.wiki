```
pyvenv /tmp/venv
/tmp/venv/bin/pip download --no-deps https://github.com/pyinstaller/pyinstaller/archive/develop.zip
unzip develop.zip
cd pyinstaller-develop/
/tmp/venv/bin/pip install -r tests/requirements-tools.txt
/tmp/venv/bin/py.test tests/unit tests/functional
```
