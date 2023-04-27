# Challenges
In the flask/flaskwebgui case there are two challenges:
- including at least 2 directories ('static' and 'templates') including subdirectories and files
- make the current path usably within the packaged application

# Including directories
In order to make a correct package with PyInstaller edit the spec file (here app.py as example):

```
a = Analysis( ['app.py'],
...
datas=[('static', 'static'), ('templates', 'templates')],
... )
```
Please note that empty directories are ignored, so place a dummy file inside if necessary.

_@linux/mac users: This works well with windows (please add linux and mac specifics if necessary)._

# Make current path usable within packaged flask app
In order to use the directories “static” and “templates” (subdirectories of app.py directory) as flask is expecting it, change the current directory to package root directory.
```os.chdir(app.root_path)```

# Example flask/flaskwebgui app

In the following a flaskwebgui app.py example is shown. The pure flask version (alternative) is commented.


```
import os
# use flask and some modules (as example)
from flask import Flask, escape, render_template, request, session
# use flask app as desktop app automatically starting browser
from flaskwebgui import FlaskUI
...
app = Flask(__name__)
...
@app.route('/')
...

# change current directory to package root directory
os.chdir(app.root_path)

# flask version (flask version with automated browser start)
# webbrowser.open('http://localhost:8080')
# app.run(host='0.0.0.0', port=8080)
  
# flaskwebgui version (desktop app for flask including browser start)
FlaskUI(app=app, server="flask", port=8080).run()
```