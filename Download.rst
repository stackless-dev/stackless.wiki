=========
Downloads
=========

Downloads for older versions of Stackless Python can be found on the `archived downloads <Archives>`_ page.

Source Code
===========

If for some reason, you are not able to obtain the source
code from the appropriate branch in the `Git repository <https://github.com/stackless-dev/stackless>`_
repository, you can download it directly from here:

- Python 3.6.4: `stackless-364-export.tar.xz`_ (16.4 MB) (md5_ 8970e694ed5c1a49247fd54137b6b862)
- Python 3.5.4: `stackless-354-export.tar.xz`_ (14.8 MB) (md5_ 97979d9585e4f193dfa9085454f3a6d9)
- Python 2.7.14: `stackless-2714-export.tar.xz`_ (12.1 MB) (md5_ 739fce11a059da5b150f631d22b3dfbd)


Binaries
========

Anaconda
--------

If you use the marvellous Python distribution `Anaconda <https://www.continuum.io/anaconda-overview>`_
or `Miniconda <https://conda.io/miniconda.html>`_ you can install Stackless-Python from the 
`anaconda.org channel stackless <https://anaconda.org/stackless>`_. 

#. Add the channel to your configuration::

   $ conda config --add channels stackless

#. Add the (meta-) package "stackless"::

   $ conda install stackless

The package "stackless" utilises the 
`conda feature mechanism <https://conda.io/docs/building/meta-yaml.html#id2>`_ 
to replace the regular C-Python by Stackless-Python.

Unix and Linux users
--------------------

Please use the source code to compile your own copy of Stackless Python or have
a look at `Miniconda <https://conda.io/miniconda.html>`_.


Mac OS X users
--------------

.. note::
   We need volunteers to build Stackless for macOS.

- Python 3.4.2: `stackless-3.4.2-macosx10.8-2015-02-15.dmg`_ (20.2 MB) (md5_ 769ee269e7df0eafb06afdd60391920a)

- Python 2.7.9: `stackless-2.7.9-macosx10.7-2015-02-08.dmg`_ (22.1 MB) (md5_ 340e5a6a0dc3a22fb0860f37f5c5365f)

These installers replace your existing Python installation.  Note that Stackless should work exactly like standard Python, if the Stackless functionality is not used.

Microsoft Windows users
-----------------------

If you do not wish to compile Stackless Python yourself,
we provide precompiled MSI installers. These installers can be used instead of the
corresponding regular C-Python installer. Alternatively you can install them alongside
C-Python, if you choose the "Install just for me" option.

Installers
~~~~~~~~~~

- Python 3.6.4 x86: `stackless-3.6.4.exe <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4.exe>`_ (30651554 Byte) (md5_ 7b4828d55f0f7602c9000f2d469a4266)
- Python 3.6.4 x86 webinstall: `stackless-3.6.4-webinstall.exe <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4-webinstall.exe>`_ (1276451 Byte) (md5_ a2fd71e3c6b5478c58adf6a6f2694c14)
- Python 3.6.4 x86-64: `stackless-3.6.4-amd64.exe <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4-amd64.exe>`_ (31706656 Byte) (md5_ da2a263b1e1fc9a1ee3861c9bb86006f)
- Python 3.6.4 x86-64 webinstall: `stackless-3.6.4-amd64-webinstall.exe <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4-amd64-webinstall.exe>`_ (1302736 Byte) (md5_ 28602fb9f86e917ba6ff64dbaa899718)
- Python 3.5.4 x86: `stackless-3.5.4.exe <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4.exe>`_ (29348732 Byte) (md5_ 252443de9fe3cc512276e6666831f65a)
- Python 3.5.4 x86 webinstall: `stackless-3.5.4-webinstall.exe <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4-webinstall.exe>`_ (930328 Byte) (md5_ 52e218b026738da2915b8d13af416e25)
- Python 3.5.4 x86-64: `stackless-3.5.4-amd64.exe <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4-amd64.exe>`_ (30079814 Byte) (md5_ c72e100abbf97a0b2f5ca4949806efef)
- Python 3.5.4 x86-64 webinstall: `stackless-3.5.4-amd64-webinstall.exe <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4-amd64-webinstall.exe>`_ (955681 Byte) (md5_ d32ac58b9d048d1c217eb56dd0d5ab46)
- Python 2.7.14: `python-2.7.14-stackless.msi`_ (20.4 MB) (md5_ 3537d61a59a08d5a1f0057962e3f3b7a)
- Python 2.7.14 amd64: `python-2.7.14.amd64-stackless.msi`_ (20.3 MB) (md5_ 59f8ab5a99921cf761e0cdb78b5cdd35)

Debug Files for *.msi-Installers

- Python 2.7.14: `python-2.7.14-pdb-stackless.zip`_ (24.6 MB) (md5_ b2c17c7115e01437e247099daaf6b6de)
- Python 2.7.14 amd64: `python-2.7.14.amd64-pdb-stackless.zip`_ (23.3 MB) (md5_ 0c402edef6ab5a9ea12abd5fa59d3695)

Embeddable Zip Files
~~~~~~~~~~~~~~~~~~~~

- Python 3.6.4 x86: `stackless-3.6.4-embed-win32.zip <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4-embed-win32.zip>`_ (6318269 Byte) (md5_ a4be914025fb9ccafbbcd855e483332d)
- Python 3.6.4 x86-64: `stackless-3.6.4-embed-amd64.zip <http://www.stackless.com/binaries/MSI/3.6.4/stackless-3.6.4-embed-amd64.zip>`_ (6998787 Byte) (md5_ 06990b39accb85f30060bc87f7fce70b)
- Python 3.5.4 x86: `stackless-3.5.4-embed-win32.zip <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4-embed-win32.zip>`_ (6247977 Byte) (md5_ 5bc2a47064abb6f9ff2eef0fbec5b6e5)
- Python 3.5.4 x86-64: `stackless-3.5.4-embed-amd64.zip <http://www.stackless.com/binaries/MSI/3.5.4/stackless-3.5.4-embed-amd64.zip>`_ (7085488 Byte) (md5_ 791aeed6d6ac9d1907a95ffb72faa33c)

PyPI Installer
--------------

.. warning::
   This installer is now deprecated, because

   * it is not compatible with newer Linux distributions
   * it depends on a misfeature of the ancient distutils
   * `Miniconda <https://conda.io/miniconda.html>`_ provides a better alternative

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
.. _`stackless-364-export.tar.xz`: http://www.stackless.com/binaries/stackless-364-export.tar.xz
.. _`stackless-354-export.tar.xz`: http://www.stackless.com/binaries/stackless-354-export.tar.xz
.. _`stackless-2714-export.tar.xz`: http://www.stackless.com/binaries/stackless-2714-export.tar.xz
.. _`packstack.org`: http://packstack.org/stackless/
.. _`stackless-3.4.2-macosx10.8-2015-02-15.dmg` : http://www.stackless.com/binaries/stackless-3.4.2-macosx10.8-2015-02-15.dmg
.. _`stackless-2.7.9-macosx10.7-2015-02-08.dmg` : http://www.stackless.com/binaries/stackless-2.7.9-macosx10.7-2015-02-08.dmg

.. _`python-2.7.14-stackless.msi` : http://www.stackless.com/binaries/python-2.7.14150-stackless.msi
.. _`python-2.7.14.amd64-stackless.msi` : http://www.stackless.com/binaries/python-2.7.14150.amd64-stackless.msi
.. _`python-2.7.14-pdb-stackless.zip` : http://www.stackless.com/binaries/python-2.7.14150-pdb-stackless.zip
.. _`python-2.7.14.amd64-pdb-stackless.zip` : http://www.stackless.com/binaries/python-2.7.14150.amd64-pdb-stackless.zip