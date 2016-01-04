This page describes the release process for PyInstaller.

### Version Scheme

Regarding version scheme, PyInstaller conforms to [pep440](https://www.python.org/dev/peps/pep-0440/). Version scheme looks like:
```
N.N[.N][.devN][+commit[.mod]]
```
Release
```
3.0
3.0.1
3.1
3.1.1
```
Prerelease
```
3.0.dev0
3.0.1.dev1
```
Source code from git
```
3.1.1.dev0+9d0e0ad
```
Source code from git with local modifications
```
3.1.1.dev0+9d0e0ad.mod
```

### Doing a Prerelease

Prerelease is useful if you want to publish PyInstaller to [PYPI](https://pypi.python.org/pypi/PyInstaller) for testing. This prereleases might be installed by users. This command will install latest prerelease available on PYPI: `pip` install --pre PyInstaller`.

* Run the following script. It will asks you a few questions. It also creates git tag, tarball and uploads tarball to PYPI.
```
./scripts/do_release
```
* Increment `devN` version number in file `./PyInstaller/__init__.py`. For example `3.0.dev6 -> 3.0.dev7`
* Commit the changed version.
* Push new version and new prerelease git tag to github:
```
git push --follow-tags
```
* Copy download source tarball from [PYPI](https://pypi.python.org/pypi/PyInstaller and append it to [github release page](https://github.com/pyinstaller/pyinstaller/releases)


### Full Release Process

1. Implement and close all issues and pull requests in a specific milestone.
1. Recompile binary bootloaders for every supported OS (Win/Lin/OSX).
1. Rebuild manual in `doc` directory.
  1. `cd doc/source`
  1. `make DO_RELEASE=1 doc`
1. Update `doc/CHANGES.rst`. Where to look for possible changes? You can look in pull requests, issues, commits, mailing list or even PyInstaller cli options (new/removed options).
1. Update `doc/CREDITS.rst`. Based on merged pull requests, this file should be updated according to that.
1. Continous integration tests should pass.
1. Run the release script `scripts/do_release` and it will do:
  * ask you a few questions - required version, ...
  * remove `.devN` from the version string
  * update date and version in `doc/CHANGES.rst`
  * create tag for the released version
  * create source tarball and uploads it to PYPI
  * increment version string for a new release: `3.0 -> 3.1.dev0`
  * commit and push changes
1. Create release on github:
  1. Go to the [PyInstaller release page](https://github.com/pyinstaller/pyinstaller/releases)
  1. Edit the latest `tag` details.
  1. Copy there changelog for the current release.
  1. Upload there `tar.gz/zip` archive that was uploaded to [PYPI](https://pypi.python.org/pypi/PyInstaller)
1. New version label for issues so that issues could be labeled by that.
1. Update [website](), [wiki](), [FAQ]().
1. Announce new release on:
    * [PyInstaller mailing list](http://groups.google.com/group/PyInstaller)
    * Python mailing List [comp.lang.python.announce](https://www.python.org/community/lists/)
1. Merge released state of ''develop'' branch to ''master'' branch.
```bash
git checkout master
  Switched to branch 'master'
# Merge the new created tag into 'master'.
# Use commit message like {{{Finished release 3.0}}}
git merge --no-ff 3.0
  Merge made by recursive.
  (Summary of changes)
# Push back to 'origin' remote location.
git push origin master
```
How a release on github should look like: https://github.com/pyinstaller/pyinstaller/releases/tag/3.0