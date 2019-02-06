Welcome to the liboqs-python wiki!

**Py roadmap for future dev:**

_These issues can go into a release/project later_

* Refactor to project
  - rework into some classes (on dev branch for user eval)
  - refactor module level liboqs var / do we need to control SO load time?
  - neat iterators for KEM & Sigs?
  - context manager for opening the SO (on dev branch for user eval)
  - map interface to the public OQS C interface (on dev branch for user eval)
  - ~~figure out namespaces/naming (instead of oqs.oqs? Pkg/module, ops.pywrap?)~~
  - support version 3, then 2?
  - ~~move tests to subdirectories~~

* User input
  - Vlad’s comments
  - Anyone else? 

* Virtual environment support
  - pip requirements (any non Py core ones? Test runner like py.test or nose?)

* Add Travis/CI
  - Needs binaries, will placing them in github release pages work?
  - Are more unit tests needed?
  - run unit tests
  - add test matrix for v 2.7, 3.x and up
  - run coverage?
  - run style check / static analysis tools?

* docs
  - does anything need to be added?
  - add docstrings

* example program
  - debug multi-platform problem with ctypes/extra 0 on windows
  - debug python2 fail for running example
  - refactor to new interface

* installer/packaging
  - https://python-packaging-user-guide.readthedocs.io/
  - add installer/setup.py script (mostly done)
  - version 0.1.0 to start
  - what else for code distribution on PyPI/cheese shop?
    - “Test PyPI“ account needed/register
    - for real cheeseshop? Needs acct on https://pypi.org
  - Freeze for end users? Or are we treating them as developers/use pip?
  - create apt pkg?
