# Introduction

The dfWinReg source code can be build using [Python distutils](http://docs.python.org/distutils/), which support building a MSI and RPM.

Or directly packaged with different package managers:

* Using Debian package tools (DEB)
* Using Mac OS X package tools (PKG)

# Dependencies

dfWinReg depends on various other projects to provide format support. These currently are:

* Python 2.7
* [six](https://pypi.python.org/pypi/six/)
* [construct](http://construct.readthedocs.org/en/latest/)
* [dfdatetime](https://github.com/log2timeline/dfdatetime)
* [libregf](https://github.com/libyal/libregf)

The check dependencies utility scripts provides an easy means to check if all dependencies are available.
```
python utils/check_dependencies.py
```

```
Checking availability and versions of dfWinReg dependencies.
[OK]		construct version: 2.5.2
[OK]		dfdatetime version: 20160311
[OK]		six version: 1.9.0
[INFO]		libregf (pyregf) version: 20160106 installed, version: 20160107 available.
```

Check if the [l2tbinaries](https://github.com/log2timeline/l2tbinaries) project already provide a pre-built version of the dependency. If not try your luck with the build instructions mentioned in the following sections.

## six

See [plaso's build instructions](https://github.com/log2timeline/plaso/wiki) on how to build and install six.

## construct

See [plaso's build instructions](https://github.com/log2timeline/plaso/wiki) on how to build and install construct.

## dfdatetime

See [dfdatetime: Building](https://github.com/log2timeline/dfdatetime/wiki/Building)

## libregf

See: [libregf: Building](https://github.com/libyal/libregf/wiki/Building)

# Building

dfWinReg uses [Python distutils](http://docs.python.org/distutils/).

You can obtain dfwinreg by checking the source out of git repository:
```
git clone https://github.com/log2timeline/dfwinreg.git
```

If you're running git on Windows make sure you have autocrlf turned off otherwise the tests using the test text files will fail.
```
git config --global core.autocrlf false
```

To build dfWinReg run:
```
python setup.py build
```

To install run:
```
sudo python setup.py install
```

On Windows sudo is not available so run the command without it but make sure you can write to the Python site-packages (or equivalent) directory. On Windows it might be easier to build and install a MSI package.

## Building a distributable source package

To build a distributable source package run:
```
python setup.py sdist
```

This will create a tar.gz file in the dist sub directory, e.g.
```
dist/dfwinreg-20151105.tar.gz
```

## Building a MSI package

To build a msi package run:
```
python setup.py bdist_msi
```

This will create a msi file in the dist sub directory, e.g.
```
dist\dfwinreg-20151105.1.win32-py2.7.msi
```

## Building a RPM package

To build a rpm package run:
```
python setup.py bdist_rpm
```

This will create a rpm file in the dist sub directory, e.g.
```
dist/dfwinreg-20151105-1.noarch.rpm
```

To install run:
```
sudo rpm -ivh dist/dfwinreg-20151105-1.noarch.rpm
```

# Using Debian package tools (DEB)

Distutils has no build-in support for building dpkg (deb) packages.

To build a dpkg package run:
```
cd dfwinreg
cp -rf config/dpkg/ debian
dpkg-buildpackage -rfakeroot
cd ..
```

This will create a deb file in the current directory, e.g.
```
python-dfwinreg_20151105-1_all.deb
```

To install run:
```
sudo dpkg -i python-dfwinreg_20151105-1_all.deb
```

# Using Mac OS X package tools (PKG)

pkgbuild can be used to create a Mac OS X package.

The following instructions show how to build dfwinreg.pkg and dfwinreg.dmg from the command line.

First build dfwinreg:
```
/usr/bin/python setup.py build
```

Next install the build files
```
/usr/bin/python setup.py install --root $PWD/tmp
```

If you are planning to distribute dfwinreg.pkg make sure it contains a copy of the APL license:
```
find $PWD/tmp -type d -name \*.egg-info -exec cp LICENSE {} \;
```

To create the package (directory):
```
pkgbuild --root $PWD/tmp --identifier com.github.log2timeline.dfwinreg --version <version> --ownership recommended ../dfwinreg-<version>.pkg
```

To create a distributable disk image:
```
hdiutil create ../dfwinreg-<version>.dmg -srcfolder ../dfwinreg-<version>.pkg -fs HFS+
```