This document explains how to install Google JS Test on your system. This is a
one-time setup process; once you've taken care of this see [Getting started][]
for a guide to writing your first test.

[Getting started]: https://github.com/google/gjstest/wiki/Getting-started

# Fast track for OS X #

On OS X you can install Google JS Test more easily by using the [Homebrew][]
package manager.

[Homebrew]: http://mxcl.github.com/homebrew/

Once you have installed Homebrew following the instructions at the link above,
simply run the following to install Google JS Test:

    brew install google-js-test

Google JS Test is now installed on your system, and there is no need to follow
the instructions below.


# Fast track for FreeBSD #

On FreeBSD the easiest way to install Google JS Test is to use the [`gjstest`
port][port]. See the [Installing Applications][handbook] section of the FreeBSD
Handbook for more info on using ports.

[port]: http://www.freebsd.org/cgi/cvsweb.cgi/ports/devel/gjstest/
[handbook]: http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/ports.html


# Fast track for Linux #

Most of the prerequisites for Google JS Test can be installed from Ubuntu's
package repository with [apt-get][]. Google JS Test does not yet have an
appropriate `apt-get` package.

[apt-get]: https://help.ubuntu.com/8.04/serverguide/C/apt-get.html


# Prerequisites #

In order to build and install Google JS Test, you need the following:

 *  OS X 10.6 or later, Linux, or some other Unix-like system. (Google JS Test
    has been tested on Ubuntu 11.04, but other versions and flavors will
    probably work.)

 *  A working C++ compiler. On OS X, install Apple's free [Xcode][].

 *  The [libxml2][] library. (This is built-in on OS X, so OS X users don't need
    to install it.)

 *  The [gflags][] library.

 *  The [glog][] library.

 *  The [protobuf][] library.

 *  The [re2][] library.

 *  The [v8][] library.

[Xcode]: http://developer.apple.com/xcode/
[libxml2]: http://xmlsoft.org/
[gflags]: http://code.google.com/p/google-gflags/
[glog]: http://code.google.com/p/google-glog/
[protobuf]: http://code.google.com/p/protobuf/
[re2]: http://code.google.com/p/re2/
[v8]: http://code.google.com/p/v8/

See the project pages for each of the prerequisite libraries to find out how to
download and install them.

# Downloading and installing #

Follow the process below to download and install Google JS Test on your system:

1. Download a tarball of `HEAD` from the git repo and extract it to a temporary
   directory.

2. Enter the temporary directory and run `make`. This will build the tool and
   all of its necessary data files.

3. Run `sudo make install`. This will install the tool and its necessary data
   files into the appropriate place on your system. (The default is
   `/usr/local`, but you can control this by setting the `PREFIX` variable when
   running `make` in both steps.)

That's it! Try running `gjstest` to make sure the installation succeeded. You
should see a message like `No tests found.`.
