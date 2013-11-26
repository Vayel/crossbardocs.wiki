# Prerequisites

We provide a bundle with binary installers for Windows for convenience [here](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip).

The binaries are setting up the latest Python 2.7 32-bit (which we recommend for both Windows 32-bit and Windows 64-bit).

Download and unpack the [bundle](http://crossbar.io.s3.amazonaws.com/download/crossbar_deps_py27_win32.zip), and then install the following **required packages**:

1. [Python](http://www.python.org/)
2. [zope.interface](https://pypi.python.org/pypi/zope.interface/4.0.5)
3. [Twisted](http://www.twistedmatrix.com/)
4. [setuptools](https://pypi.python.org/pypi/setuptools/)
5. [pyOpenSSL](https://pypi.python.org/pypi/pyOpenSSL/0.13.1)
6. [pycrypto](https://pypi.python.org/pypi/pycrypto)

**Optionally**, for higher performance, install:

1. [pywin32](http://sourceforge.net/projects/pywin32/)
2. [wsaccel](https://pypi.python.org/pypi/wsaccel/)
3. [ujson](https://pypi.python.org/pypi/ujson)

**Optionally**, for Oracle and/or PostgreSQL integration, install:

1. [cx_Oracle](http://cx-oracle.sourceforge.net/)
2. [psycopg2](https://pypi.python.org/pypi/psycopg2/2.5.1)

Note that for Oracle you will need Oracle database drivers installed also.

# Crossbar.io

Make sure you have `C:\Python27\Scripts` on your `PATH`, open a Windows command shell and then install [Crossbar.io](https://pypi.python.org/pypi/crossbar/) by doing:

    easy_install crossbar

This should install **Crossbar.io** from the Python Package Index and all non-binary dependencies automatically.

# Test

Open a Windows command shell and start the **Crossbar.io** server:

    crossbar start

and open `http://127.0.0.1:8080` in your browser.