#summary A guide to getting Google JS Test set up on your system.

This document explains how to install Google JS Test on your system. This is a
one-time setup process; once you've taken care of this see GettingStarted for a
guide to writing your first test.

<wiki:toc />


=Fast track for OS X=

On OS X you can install Google JS Test more easily by using the
[http://mxcl.github.com/homebrew/ Homebrew] package manager.

Once you have installed Homebrew following the instructions at the link above,
simply run the following to install Google JS Test:

{{{
brew install google-js-test
}}}

Google JS Test is now installed on your system, and there is no need to follow
the instructions below.


=Fast track for FreeBSD=

On FreeBSD the easiest way to install Google JS Test is to use the
[http://www.freebsd.org/cgi/cvsweb.cgi/ports/devel/gjstest/ `gjstest` port].
See the [http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/ports.html Installing Applications]
section of the FreeBSD Handbook for more info on using ports.


=Fast track for Linux=

Most of the prerequisites for Google JS Test can be installed from Ubuntu's
package repository with
[https://help.ubuntu.com/8.04/serverguide/C/apt-get.html apt-get]. Google JS
Test does not yet have an appropriate `apt-get` package, but we'd love your
help in creating one. Please email the
[http://groups.google.com/group/google-js-test discussion group] if you're
interested.

=Prerequisites=

In order to build and install Google JS Test, you need the following:

 *  OS X 10.6 or later, Linux, or some other Unix-like system. (Google JS Test has been tested on Ubuntu 11.04, but other versions and flavors will probably work.)

 *  A working C++ compiler. On OS X, install Apple's free [http://developer.apple.com/xcode/ Xcode].

 *  The [http://xmlsoft.org/ libxml2] library. (This is built-in on OS X, so OS X users don't need to install it.)

 *  The [http://code.google.com/p/google-gflags/ gflags] library.

 *  The [http://code.google.com/p/google-glog/ glog] library.

 *  The [http://code.google.com/p/protobuf/ protobuf] library.

 *  The [http://code.google.com/p/re2/ re2] library.

 *  The [http://code.google.com/p/v8/ v8] library.

See the project pages for each of the prerequisite libraries to find out how to
download and install them.

=Downloading and installing=

Follow the process below to download and install Google JS Test on your system:

  # Download the latest release from the [http://code.google.com/p/google-js-test/ project homepage] and extract it to a temporary directory.
  # Enter the temporary directory and run `make`. This will build the tool and all of its necessary data files.
  # Run `sudo make install`. This will install the tool and its necessary data files into the appropriate place on your system. (The default is `/usr/local`, but you can control this by setting the `PREFIX` variable when running `make` in both steps.)

That's it! Try running `gjstest` to make sure the installation succeeded. You
should see a message like `No tests found.`.
