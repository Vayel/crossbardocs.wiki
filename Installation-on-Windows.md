# Prerequisites

We provide a bundle with binary installers for Windows for convenience [here](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip).

The binaries are setting up the latest Python 2.7 32-bit (which we recommend for both Windows 32-bit and Windows 64-bit).

Download and unpack the [bundle](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip), and then install the following **required packages**:

1. [Python](http://www.python.org/)
2. [pip](https://pypi.python.org/pypi/pip)
3. [Microsoft Visual C++ 2008 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=29)
4. [OpenSSL](http://www.openssl.org/related/binaries.html)
5. [cffi](https://pypi.python.org/pypi/cffi)
6. [cryptography](https://pypi.python.org/pypi/cryptography)
7. [pyOpenSSL](https://pypi.python.org/pypi/pyOpenSSL)
8. [zope.interface](https://pypi.python.org/pypi/zope.interface/)
9. [Twisted](http://www.twistedmatrix.com/)
10. [msgpack-python](https://pypi.python.org/pypi/msgpack-python)
11. [psutil](https://pypi.python.org/pypi/psutil)

**Optionally**, for higher performance, install:

1. [pywin32](http://sourceforge.net/projects/pywin32/)
2. [wsaccel](https://pypi.python.org/pypi/wsaccel/)
3. [ujson](https://pypi.python.org/pypi/ujson)

**Optionally**, for Oracle and/or PostgreSQL integration, install:

1. [cx_Oracle](http://cx-oracle.sourceforge.net/)
2. [psycopg2](https://pypi.python.org/pypi/psycopg2/)

Note that for Oracle you will need Oracle database drivers installed also.

# Crossbar.io

Make sure you have `C:\Python27\Scripts` on your `PATH`, open a Windows command shell and then install [Crossbar.io](https://pypi.python.org/pypi/crossbar/) by doing:

    easy_install crossbar

This should install **Crossbar.io** from the Python Package Index and all non-binary dependencies automatically.

# Test

Open a Windows command shell and start the **Crossbar.io** server:

    crossbar start

and open `http://127.0.0.1:8080` in your browser.

http://www.lfd.uci.edu/~gohlke/pythonlibs/

http://www.python.org/ftp/python/2.7.6/python-2.7.6.msi

PATH: C:\Python27;C:\Python27\Scripts;


http://www.pip-installer.org/en/latest/installing.html



vcredist_x86.exe
Win32OpenSSL_Light-1_0_1f.exe
cffi-0.8.1.win32-py2.7.exe
cryptography-0.2.2.win32-py2.7.exe
pyOpenSSL-0.14.win32.exe
psutil-1.2.1.win32-py2.7.exe
msgpack-python-0.4.1.win32-py2.7.exe
pywin32-218.win32-py2.7.exe
zope.interface-4.0.5.win32-py2.7.exe
Twisted-13.2.0.win32-py2.7.msi
wsaccel-0.6.2.win32-py2.7.exe
ujson-1.33.win32-py2.7.exe


pip install crossbar

C:\Dokumente und Einstellungen\Administrator>crossbar version

Crossbar.io software versions:

Crossbar.io     : 0.9.0-5
Autobahn        : 0.8.4-2
Twisted         : 13.2.0-IOCPReactor
Python          : 2.7.6
UTF8 Validator  : wsaccel-0.6.2
XOR Masker      : wsaccel-0.6.2

