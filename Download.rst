=========
Downloads
=========

Downloads for older versions of Stackless Python can be found on the `archived downloads <Archives>`_ page.

Source Code
===========

If for some reason, you are not able to obtain the source
code from the appropriate branch in the `Mercurial <Mercurial>`_
repository, you can download it directly from here:

- Python 3.4.2: `stackless-342-export.tar.xz`_ (13.7 MB) (md5_ 15c82e4d8634552e9d7a3fe617ca6075)
- Python 3.3.6: `stackless-336-export.tar.xz`_ (11.7 MB) (md5_ 500160803d65cf79fb7eb95fa3dea634)
- Python 3.2.5: `stackless-325-export.tar.bz2`_ (11.2 MB) (md5_ 39eebb5701ca0afd0f73507fbfeda7fb)
- Python 3.2.5: `stackless-325-export.tar.xz`_ (9.0 MB) (md5_ 0a394b54ac8c5ba0406d24f9fe3b554c)
- Python 2.7.12: `stackless-2712-export.tar.xz`_ (12.0 MB) (md5_ c610611b39ee374ae36e891c5c739f39)


Binaries
========

Unix and Linux users
--------------------

Please use the source code to compile
your own copy of Stackless Python.

Alternatively, for the versions of Stackless which it
supports, you may be able to make use of the
PyPI `stackless-python <https://pypi.python.org/pypi/stackless-python>`_ installer.
See below for details.

Mac OS X users
--------------

  - Python 3.4.2: `stackless-3.4.2-macosx10.8-2015-02-15.dmg`_ (20.2 MB) (md5_ 769ee269e7df0eafb06afdd60391920a)
  - Python 3.3.5: `stackless-3.3.5-macosx10.7-2014-07-28.dmg`_ (20.2 MB) (md5_ 0f314de9caf43fc28316ec0e943f0c4c)
  - Python 2.7.9: `stackless-2.7.9-macosx10.7-2015-02-08.dmg`_ (22.1 MB) (md5_ 340e5a6a0dc3a22fb0860f37f5c5365f)

These installers replace your existing Python installation.  Note that Stackless should work exactly like standard Python, if the Stackless functionality is not used.

Microsoft Windows users
-----------------------

If you do not wish to compile Stackless Python yourself,
we provide precompiled MSI installers. These installers can be used instead of the
corresponding regular C-Python installer. Alternatively you can install them alongside
C-Python, if you choose the "Install just for me" option.

Installers
----------

  - Python 3.3.6: `python-3.3.6-stackless.msi`_ (21.1 MB) (md5_ 41b1dba020023ed9e8e17e7d4ecd36f8)
  - Python 3.3.6.amd64: `python-3.3.6.amd64-stackless.msi`_ (21.7 MB) (md5_ 035614d81ff2427af84e0dc52624d506)
  - Python 2.7.12: `python-2.7.12-stackless.msi`_ (19.0 MB) (md5_ b0d26591b11d70b71f16f354fc5bf011)
  - Python 2.7.12 amd64: `python-2.7.12.amd64-stackless.msi`_ (19.0 MB) (md5_ 91e66911d35aeebb378e81e24b3bcc79)

Debug Files
  - Python 2.7.12: `python-2.7.12-pdb-stackless.zip`_ (22.8 MB) (md5_ 37c7fb1cc13387bb9585507cb5cff30b)
  - Python 2.7.12 amd64: `python-2.7.12.amd64-pdb-stackless.zip`_ (21.5 MB) (md5_ b1417a904123bd1481d40457c87e6f74)


PyPI Installer
--------------

.. note::
   On Debian based system the pip installer needs to compile some missing modules. Therefore you need to
   install various development packages. See https://bitbucket.org/akruis/slp-installer/issue/5.

If you are using Python 2.7.x (x>=3) on Linux amd64 or Windows you can use the
PyPI `stackless-python <https://pypi.python.org/pypi/stackless-python>`_ installer.
It works with `pip <https://pypi.python.org/pypi/pip>`_ or
``easyinstall`` from `distribute <https://pypi.python.org/pypi/distribute>`_ or
`setuptools <https://pypi.python.org/pypi/setuptools>`_.
It is compatible with `virtualenv <https://pypi.python.org/pypi/virtualenv>`_.
Simply run::

   > pip install stackless-python

or::

   > easy_install stackless-python



.. _md5: MD5
.. _`stackless-342-export.tar.xz`: http://www.stackless.com/binaries/stackless-342-export.tar.xz
.. _`stackless-336-export.tar.xz`: http://www.stackless.com/binaries/stackless-336-export.tar.xz
.. _`stackless-325-export.tar.bz2`: http://www.stackless.com/binaries/stackless-325-export.tar.bz2
.. _`stackless-325-export.tar.xz`: http://www.stackless.com/binaries/stackless-325-export.tar.xz
.. _`stackless-2712-export.tar.xz`: http://www.stackless.com/binaries/stackless-2712-export.tar.xz
.. _`packstack.org`: http://packstack.org/stackless/
.. _`stackless-3.4.2-macosx10.8-2015-02-15.dmg` : http://www.stackless.com/binaries/stackless-3.4.2-macosx10.8-2015-02-15.dmg
.. _`stackless-3.3.5-macosx10.7-2014-07-28.dmg` : http://www.stackless.com/binaries/stackless-3.3.5-macosx10.7-2014-07-28.dmg
.. _`stackless-2.7.9-macosx10.7-2015-02-08.dmg` : http://www.stackless.com/binaries/stackless-2.7.9-macosx10.7-2015-02-08.dmg

.. _`python-3.3.6.amd64-stackless.msi` : http://www.stackless.com/binaries/python-3.3.6150.amd64-stackless.msi
.. _`python-3.3.6-stackless.msi` : http://www.stackless.com/binaries/python-3.3.6150-stackless.msi
.. _`python-2.7.12-stackless.msi` : http://www.stackless.com/binaries/python-2.7.12150-stackless.msi
.. _`python-2.7.12.amd64-stackless.msi` : http://www.stackless.com/binaries/python-2.7.12150.amd64-stackless.msi
.. _`python-2.7.12-pdb-stackless.zip` : http://www.stackless.com/binaries/python-2.7.12150-pdb-stackless.zip
.. _`python-2.7.12.amd64-pdb-stackless.zip` : http://www.stackless.com/binaries/python-2.7.12150.amd64-pdb-stackless.zip

