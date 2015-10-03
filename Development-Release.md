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

1. Update `doc/CHANGES.rst`. Where to look for possible changes? You can look in pull requests, issues, commits, mailing list or even PyInstaller cli options (new/removed options).
1. Update `doc/CREDITS.rst`. Based on merged pull requests, this file should be updated according to that.
1. Create release on github:
  1. Go to the [PyInstaller release page](https://github.com/pyinstaller/pyinstaller/releases)
  1. Edit the latest `tag` details.
  1. Copy there changelog for the current release.
  1. Upload there `tar.gz/zip` archive that was uploaded to [PYPI](https://pypi.python.org/pypi/PyInstaller)


## TODO: This page has still to be rewritten to reflect the new workflow, as described [[Development Workflow]]

### Preparation

1. Discuss plan for next release in mailing list.
1. Create new milestone.
1. Assign new tickets to this milestone.
1. Implement and close all tickets in a specific milestone.

### Release

1. Be sure that the current code configures and compiles.
1. Recompile binary bootloaders for every supported OS (32bit and 64bit)
   * _Windows_: Visual Studio 2008 / Mingw-w64 for _python3_ branch
   * _Linux_: LSB 4.0 (Linux Standard Base)
   * _Mac OS X_: clang from XCode
1. Run tests on Win, Linux and Mac (32bit and 64bit) with different python versions.
1. Update doc/CHANGES.txt file.
1. Update the manual and man pages. Commit these changes.
1. Create a branch for release preparation: `git flow release start 2.1`
1. Remove  `'dev', git.get_repo_revision()` from version in `PyInstaller.__init__.py`. Commit to git, but do not push yet.
1. Force rebuilding doc/source/_definitions.txt: `make -B -C doc/source/ _definitions.txt`
1. Build html and pdf manuals with new version: `make -C doc/source/ doc`. Commit to git, but do not push yet.
1. Optional: Build binaries of some real app with new version
1. Finish release preparation: `git flow release finish`. This will tags the release. Do not push.
1. Use the this [helper-script](https://github.com/pyinstaller/deploy) to buid the release-files:
   1. Clone your local repo to ensure that everything is there and all .git files are removed.
   1. Build release files (.tgz, .zip, ...).
1. Test release files.
1. Upload release files to pypi and sourceforge.
1. Update wiki, FAQ.
1. Announce new release on:
    * [PyInstaller Mailing List](http://groups-beta.google.com/group/PyInstaller)
    * comp.lang.python, comp.lang.python.announce
    * [Freshmeat](http://freshmeat.net/projects/pyinstaller)
    * [PyPi](http://pypi.python.org/pypi/PyInstaller)
1. Update Github issues with new version number for bug reporting for this new version.
1. Increment PyInstaller version in `develop`, restore `'dev', git.get_repo_revision()` in version in `PyInstaller.__init__.py` and commit change as "Post-release version bump."
1. Now push your changes to origin: `git push ; git push --tags`
1. Merge released state of ''develop'' branch to ''master'' branch.
```bash
git checkout master
  Switched to branch 'master'
# Use commit message like {{{Finished release 2.1.}}}
git merge --no-ff develop
  Merge made by recursive.
  (Summary of changes)
# Create a signed tag in git.
git tag -s v2.1 -m 'PyInstaller 2.1'
# Push tags back to 'origin' remote location.
git push --tags
```
How a release on github should look like: https://github.com/pyinstaller/pyinstaller/releases/tag/v2.1