## Current Priority
(Priority might change over time.)

**Improve and stabilize test suite.**

## Status
* separate codebase for Python 2 and Python 3
* feature parity with Python 2 version
* test suite broken
* built-in support for many third-packages not working
* only some features are working and not on all supported platforms

## Goals
* single codebase for Python 2 and Python 3
* support Python 3.3 and later by keeping compatible with Python 2.7 (or even 2.6)
* full unicode support
  * unicode module-names
  * building on non-ascii pathnames
  * running in non-ascii pathnames
* port all features from Python 2 version
* port support for many third-packages
* stability under Windows, Linux and Mac OS X
* drop legacy and a lot of platform-specific code
* long-term readable and maintainable codebase
* extensive test suite
* introduce continuous integration process
* enhancements to the modulegraph package
* coordinate effort with community needs


# Test Suite Todo
* use [AppVeyor](http://www.appveyor.com/) to run tests on Windows
  * list of tools available on AppVeyor: http://www.appveyor.com/docs/installed-software
* use [Travis](https://travis-ci.org/) to run tests on Linux
* use [Tox](https://testrun.org/tox/latest/) to manage virtualenvs and run tests with several python versions
* use [Nose Framework]() to run tests. - links
  * https://github.com/nose-devs/nose2/wiki/Plugins
  * https://github.com/nose-devs/nose2
  * https://nose2.readthedocs.org/en/latest/plugins/outcomes.html
  * https://nose2.readthedocs.org/en/latest/such_dsl.html
* divide tests into groups
  * _unit_ - simple unit tests
  * _functional_ - Create exe from .py file and run the exe, check exit code of exe
* try behavior-driven tramework [Behave](https://pythonhosted.org/behave/index.html) - https://en.wikipedia.org/wiki/Behavior-driven_development
* examples of test organization:
  * https://github.com/thedrow/nose2-testsuite
  * https://github.com/simplejson/simplejson/tree/master/simplejson/tests
* examples of tox/travis/appveyor confguration:
  * http://tomassetti.me/continous-integration-on-linux-and-windows-travis-and-appveyor/
  * travis:
    * http://docs.travis-ci.com/user/languages/python/
    * https://github.com/yahoo/redislite
    * https://github.com/tornadoweb/tornado/blob/master/.travis.yml
    * https://github.com/jaimeMF/youtube-dl-api-server/commit/cf53dcff08826f1d79ad629afe8ef376cd92f1e1
  * appveyor
    * how to install pywin32 -https://github.com/joachimmetz/dfvfs/commit/829c9f63e6ba19a56ef5905715bf88dc04108c18
  * tox
    * https://pypi.python.org/pypi/tox-travis/0.1
    * http://jsatt.com/blog/using-tox-with-travis-ci-to-test-django-apps/
* for functional tests find any external process executor wrapper
  * https://pypi.python.org/pypi?%3Aaction=search&term=exec&submit=search
  * https://executor.readthedocs.org/en/latest/#the-executor-module
  * https://pypi.python.org/pypi/executor/4.4

## Questions
* Is there any Python library for managing subprocesses and stdin/out/err?
  * Would be useful for _freeze_ tests.
* What config format for tests to use?

## Resources
* **http://tomassetti.me/continous-integration-on-linux-and-windows-travis-and-appveyor/**
* https://github.com/sympy/sympy/wiki/Using-Tox
* https://github.com/redis/hiredis-py
* https://github.com/Mindwerks/worldengine
* https://pypi.python.org/pypi/tox/2.0.2
* https://testrun.org/tox/latest/
* https://nose.readthedocs.org/en/latest/
* http://www.voidspace.org.uk/python/articles/testing/user-stories.shtml
* https://github.com/yahoo/redislite