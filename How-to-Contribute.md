### You are very welcome to contribute! 
Since as of now all core-developers are working on PyInstaller in their spare-time,
you can help us (and the project) most if you are following some simple guidelines.
The higher the quality of your contribution, the less work we have incorporating them
and the earlier we will be able to incorporate them :-)

### How you can help

Some ideas how you can help:

* **Answer [support tickets](https://github.com/pyinstaller/pyinstaller/issues?q=is%3Aopen+is%3Aissue+label%3Asupport):** Often the user just needs to be pointed to the fitting section in the manual.

* **Triage [issues](https://github.com/pyinstaller/pyinstaller/issues?q=is%3Aopen)**, which mean: read the report; ask the issue requester to provide missing information and to try with the latest development version; ensure there is a *minimal* example; ensure the issue-reporter followed all steps in [[If Things Go Wrong]] and [Make sure everything is packaged](How-to-Report-Bugs#make-sure-everything-is-packaged-correctly). If you are able reproduce the problem, and track down the bug, this would be a *great* help for the core-developers.

* **Help improving the documentation:** There is a list of [documentation issues](https://github.com/pyinstaller/pyinstaller/issues?q=is%3Aopen+is%3Aissue+label%3Adocumentation) you can pick one from. Please provide a pull-request for your changes.

* **Pick an [issue requesting a pull-request](https://github.com/pyinstaller/pyinstaller/issues?q=is%3Aopen+is%3Aissue+label%3A%22needs+a+PR%22)** and provide one.

* **Review [pull requests](https://github.com/pyinstaller/pyinstaller/pulls):** Are the commit messages following the guideline [Development Commit Messages]; do all new files have a copyright-header (esp. for hooks this is often missing); is the code okay; etc.

* Scan the [list of open issues](https://github.com/pyinstaller/pyinstaller/issues?utf8=%E2%9C%93&q=is%3Aopen%20is%3Aissue) and pick some task :-)

Thanks!

### More Details

Some thing to keep in mind:
* Supported Python version for PyInstaller 3.2.1 are Python 2.7, 3.3–3.5. You code should be compatible with this version. Python 3.6 will be supported in the next release (PyInstaller 3.3) and can already be tested from the current development version.
* Please follow your commit guidelines at [[Development Commit Messages]].
* Commit often and in logical chunks, see [Development guidelines for commits](Development#guidelines-for-commits).
* Every source file is expected to contain the copyright header:
  ```
  #-----------------------------------------------------------------------------
  # Copyright (c) 2005-2016, PyInstaller Development Team.
  #
  # Distributed under the terms of the GNU General Public License with exception
  # for distributing bootloader.
  #
  # The full license is in the file COPYING.txt, distributed with this software.
  #-----------------------------------------------------------------------------
  ```

* If you plan to contribute frequently, just ask for write access to the main git repository. We would be glad to welcome you in the team!

#### And this is how it works:

* Create an account on https://github.com
* Create a fork of project [pyinstaller/pyinstaller](https://github.com/pyinstaller/pyinstaller/)  on github.
* Set up your git client by following [this documentation on github](http://help.github.com/set-up-git-redirect).
* Clone your fork to your local machine.
  ```bash
  git clone git@github.com:GIT_USERNAME/pyinstaller.git
  ```
* If you are going to implement a hook, start with creating a minimalistic build-test (see below).
   You will need to test your hook anyway, so why not use a build-test from the start?
* Incorporate your changes into PyInstaller.
* Test your changes by running ''all'' build tests to ensure nothing else is broken. Please test on as many platform as you can.
* Push you work up to your fork on github.
* Create a pull request on github. 
* For syncing your fork with the PyInstaller upstream repository see [syncing a fork at github](https://help.github.com/articles/syncing-a-fork)

#### The test workflow

* If those tests will be interactive (user has to click on a button), then it should go into 
   `./tests/interactive/`, test for hooks (and suchlike) go into `./tests/libraries/`.
   If you are working on a core function, `./tests/basic/` or `./tests/import/` are appropriate.
* If you have more test files, create them with file name prefix `test_yourtest_`.
* If your test should be run in `--onefile` mode then create it with file name prefix `test_onefile_`
* Usually for a test you do not need create `.spec` file. It will be created automatically.
* If your test needs special options or settings then you probably need to create `.spec` file.  If so then append your test file name to the list `SPEC_FILE` in `./tests/runtests.py` otherwise your .spec file will be removed.
* If your test depends on some libraries, append test name and required libraries to the list `self.MODULES`  in `./tests/runtests.py`.
* If your test is just for a specific OS or Python version append your test name to the list `self.MIN_VERSION_OR_OS` in `./tests/runtests.py`.
* To run a single test:
  ```bash
  cd tests
  python runtests.py libraries/test_yourtestname
  ```
* To run all tests:
  ```bash
  cd tests
  python runtests.py 
  ```
* To run all interactive tests:
  ```bash
  cd tests
  python runtests.py -i
  ```
* Test success depends on zero exit status of created binary. 