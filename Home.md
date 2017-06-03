dfWinReg, or Digital Forensics Windows Registry, provides read-only access to Windows Registry objects. The goal of dfWinReg is to provide a generic interface for accessing Windows Registry objects that resembles the Registry key hierarchy as seen on a live Windows system.

dfWinReg originates from the [Plaso project](https://github.com/log2timeline/plaso) and is also based on ideas from the [winreg-kb project](https://github.com/libyal/winreg-kb). It was largely rewritten and made into a stand-alone project to provide more flexibility and allow other projects to make use of Windows Registry functionality.

dfWinReg is currently implemented as a Python module. A packaged version can be found on the [Downloads](https://github.com/log2timeline/dfwinreg/releases) page.

**Note that is project is a continuous work in progress.**

For more information see:

* [How to build from source](https://github.com/log2timeline/dfwinreg/wiki/Building)
* [Downloads](https://github.com/log2timeline/dfwinreg/releases)
* [Roadmap](https://github.com/log2timeline/dfwinreg/wiki/Roadmap)

### Project status

[Travis-CI](https://travis-ci.org/) | [AppVeyor](https://ci.appveyor.com) | [Coveralls](https://coveralls.io/) | [PyPI](https://pypi.python.org/pypi)
--- | --- | --- | --- 
[![Build Status](https://travis-ci.org/log2timeline/dfwinreg.svg)](https://travis-ci.org/log2timeline/dfwinreg) | [![Build status](https://ci.appveyor.com/api/projects/status/v7y23kxiytp1vhvb?svg=true)](https://ci.appveyor.com/project/joachimmetz/dfwinreg) | [![Coverage Status](https://coveralls.io/repos/log2timeline/dfwinreg/badge.svg?branch=master&service=github)](https://coveralls.io/github/log2timeline/dfwinreg?branch=master) | [![PyPI version](https://badge.fury.io/py/dfwinreg.svg)](https://badge.fury.io/py/dfwinreg)

### Supported Formats

* REGF (Requires: [libregf/pyregf](https://github.com/libyal/libregf))
