## Packaging from setuptools entry point

setuptools/pkg_resources have a feature called [Automatic Script Creation](http://peak.telecommunity.com/DevCenter/setuptools#automatic-script-creation). If your Python package is using this feature to create console or gui scripts, you will have a hard time packaging this with PyInstaller. The reason for this is that the generated script basically looks like this one:

```python
from pkg_resources import load_entry_point
load_entry_point('myCoolApp==0.4.3', 'console_scripts', 'myEntryPoint')()
```
So it does not import you module, but out-tasks this to `load_entry_point`. PyInstaller can not detect this when passed the script.

### The Recipe

Now instead of running `Analysis()` on your _script_, simply run `Entrypoint()` (see below) on the _entry point definition_:

```python
a = Entrypoint('myCoolApp', 'console_scripts', 'myEntryPoint')
```

`Entrypoint()` automatically creates and analysis a script which basically does the same has the one show on the top of this page – but using a syntax, !PyInstaller can analyze.

For this to work, put the following snippet into you .spec file:
```python
def Entrypoint(dist, group, name,
               scripts=None, pathex=None, hookspath=None, excludes=None):
    import pkg_resources
    scripts = scripts or []
    pathex = pathex or []
    # get the entry point
    ep = pkg_resources.get_entry_info(dist, group, name)
    # insert path of the egg at the verify front of the search path
    pathex = [ep.dist.location] + pathex
    # script name must not be a valid module name to avoid name clashes on import
    script_path = os.path.join(BUILDPATH, name+'-script.py')
    print "writjng script for entry point", dist, group, name
    fp = open(script_path, 'w')
    try:
        print >>fp, "import", ep.module_name
        print >>fp, "%s.%s()" % (ep.module_name, '.'.join(ep.attrs))
    finally:
        fp.close()
    return Analysis(scripts + [script_path], pathex, hookspath, excludes)
```