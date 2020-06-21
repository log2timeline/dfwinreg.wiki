dfWinReg, or Digital Forensics Windows Registry, provides read-only access to Windows Registry objects. The goal of dfWinReg is to provide a generic interface for accessing Windows Registry objects that resembles the Registry key hierarchy as seen on a live Windows system.

dfWinReg originates from the [Plaso project](https://github.com/log2timeline/plaso) and is also based on ideas from the [winreg-kb project](https://github.com/libyal/winreg-kb). It was largely rewritten and made into a stand-alone project to provide more flexibility and allow other projects to make use of Windows Registry functionality.

dfWinReg is currently implemented as a Python module. A packaged version can be found on the [Downloads](https://github.com/log2timeline/dfwinreg/releases) page.

**Note that is project is a continuous work in progress.**

For more information see:

* [How to build from source](https://github.com/log2timeline/dfwinreg/wiki/Building)
* [Downloads](https://github.com/log2timeline/dfwinreg/releases)
* [Documentation](https://dfwinreg.readthedocs.io/en/latest)
* [Roadmap](https://github.com/log2timeline/dfwinreg/wiki/Roadmap)

### Project status

[Travis-CI](https://travis-ci.com/) | [AppVeyor](https://ci.appveyor.com) | [Codecov](https://codecov.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | --- 
[![Build Status](https://travis-ci.com/log2timeline/dfwinreg.svg)](https://travis-ci.com/log2timeline/dfwinreg) | [![Build status](https://ci.appveyor.com/api/projects/status/70189syhb27o39a1/branch/master?svg=true)](https://ci.appveyor.com/project/Log2timeline/dfwinreg/branch/master) | [![codecov](https://codecov.io/gh/log2timeline/dfwinreg/branch/master/graph/badge.svg)](https://codecov.io/gh/log2timeline/dfwinreg) | [![PyPI version](https://badge.fury.io/py/dfwinreg.svg)](https://badge.fury.io/py/dfwinreg)

### Supported Formats

* REGF (Requires: [libregf/pyregf](https://github.com/libyal/libregf))
