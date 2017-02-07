## Platforms

Tested on:
- <a href="https://getfedora.org">Fedora Linux</a> 19-25
- <a href="https://www.debian.org">Debian</a> 7-8
- <a href="https://www.freebsd.org">FreeBSD</a> 10.1
- <a href="https://www.openbsd.org">OpenBSD</a> 5.6
- <a href="https://www.apple.com">Mac OS X</a> 10.6.8 - 10.10.1
- <a href="https://www.microsoft.com">Microsoft Windows</a> Vista, 7, 8.0, 8.1, 10.

## Build steps

On the first time that you build, you need to regenerate some build files with the command:

    cd <ISSUEDB-SRC>

    sh autogen.sh

<br>
Where <span style="color:green"><ISSUEDB-SRC></span> is the directory of the issuedb source code.
<br>
Enter on issuedb source directory.

    cd <ISSUEDB-SRC>

    mkdir -p build

    cd build

    ../configure --prefix=<INSTALL-DIR>

    make

### Execution

    ./issuedb

### Installation

To install on the prefix specified in configure call:

    make install

<br>
Where <span style="color:green"><INSTALL-DIR></span> is the directory for installation of issuedb application.
<br>
Enter on installation directory:

    cd <INSTALL-DIR>/bin

<br>
Execute the main application:

    ./issuedb
<br/>
After this will be generated a file named issues.db that is a <a href="http://www.sqlite.org/">SQLite</a> database file.

## Mac OS X

On Mac OS X is used MacPorts environment to build issuedb. You need to install the development tools to build and <a href="http://xquartz.macosforge.org/landing/">XQuartz</a> to execute application.
<br/>

## Microsoft Windows using MinGW / Msys


On <a href="http://www.microsoft.com/">Microsoft Windows</a>, issuedb is built using <a href="http://www.mingw.org/">MinGW / Msys</a>

Unpack and cd to directory:

    cd <ISSUEDB-SRC>

<br>
Enter on third applications directory and uncompress <a href="http://www.gtk.org/">GTK+</a> libraries and headers:

    cd third/gtk+/

    unzip gtk+-bundle_2.24.10-20120208_win32.zip

<br>
Go back to the main directory and enter on a directory to build issuedb:

    cd <ISSUEDB-SRC>

<br>
Compile using Makefile:

    make -f etc/Makefile-MinGW

*Binaries will be generated on build/win32 directory.*

<br>
or compile using shell script:

    sh etc/compile-mingw.sh

*Binaries will be generated on src directory.*