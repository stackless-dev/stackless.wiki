=========
Downloads
=========

.. note::

  All downloadable binaries and checksums are
  `mirrored here`_. If you wish an independent
  source to verify checksums from, it may also
  serve that purpose.

Source Code
===========

If for some reason, you are not able to obtain the source
code from the appropriate branch in the `Mercurial`:trac:
repository, you can download it directly from here:

- Python 3.4.2: `stackless-342-export.tar.xz`_ (13.7 MB) (md5_ 15c82e4d8634552e9d7a3fe617ca6075)
- Python 3.3.6: `stackless-336-export.tar.xz`_ (11.7 MB) (md5_ 500160803d65cf79fb7eb95fa3dea634)
- Python 3.2.5: `stackless-325-export.tar.bz2`_ (11.2 MB) (md5_ 39eebb5701ca0afd0f73507fbfeda7fb)
- Python 3.2.5: `stackless-325-export.tar.xz`_ (9.0 MB) (md5_ 0a394b54ac8c5ba0406d24f9fe3b554c)
- Python 2.7.9: `stackless-279-export.tar.xz`_ (11.7 MB) (md5_ 35307558796389aa51d96b0bc83f6f6f)


Binaries
========

Unix and Linux users
--------------------

Debian
~~~~~~

The following GNU/Debian 7.2 64-bit packages (/opt is installation root) are provided by a third party and are mirrored (from `packstack.org`_):

- Python 3.2.2: `stackless3.2_3.2.2-2_amd64.deb`_ (27.0 MB) (md5_ 602380871d2106343ea18853f400ea0f)
- Python 2.7.6: `stackless2.7_2.7.6-1_amd64.deb`_ (28.0 MB) (md5_ 38ab74606a144015e85d06630ce51e76)
- Python 2.6.5: `stackless2.6_2.6.5-1_amd64.deb`_ (22.5 MB) (md5_ c3822ced652fce309a4ef82a8e5d037a)

Other variants
~~~~~~~~~~~~~~

Please use the `Mercurial`:trac: repository to compile
your own copy of Stackless Python. The directory structure
follows that of the main Python repository.

Alternatively, for the versions of Stackless which it
supports, you may be able to make use of the
PyPI `stackless-python <https://pypi.python.org/pypi/stackless-python>`_ installer.
See below for details.

Alternatively, for the versions of Stackless which it
supports, you may be able to make use of the StaticPython_
project. StaticPython is a custom distribution of both
Python and Stackless Python statically linked for 32-bit
Linux, so it makes it possible to try the supported versions
of either without actually installing them.

Mac OS X users
--------------

  - Python 3.4.2: `stackless-3.4.2-macosx10.8-2015-02-15.dmg`_ (20.2 MB) (md5_ 769ee269e7df0eafb06afdd60391920a)
  - Python 3.3.5: `stackless-3.3.5-macosx10.7-2014-07-28.dmg`_ (20.2 MB) (md5_ 0f314de9caf43fc28316ec0e943f0c4c)
  - Python 2.7.9: `stackless-2.7.9-macosx10.7-2015-02-08.dmg`_ (22.1 MB) (md5_ 340e5a6a0dc3a22fb0860f37f5c5365f)
  - Python 2.6.5: `stackless-2.6.5-macosx10.5-2010-03-24.dmg`_ (17.9 MB) (md5_ c2f1475d4b43c3727dda5a02da68093c)

These installers replace your existing Python installation.  Note that Stackless should work exactly like standard Python, if the Stackless functionality is not used.

Microsoft Windows users
-----------------------

If you do not wish to compile Stackless Python yourself,
we provide three ways in which you can install a precompiled
version. The most straightforward way is using one of the
provided installers, while the less straightforward way is
converting an existing Python installation into a Stackless
one.

Installers
----------

  - Python 3.3.6: `python-3.3.6-stackless.msi`_ (21.1 MB) (md5_ 41b1dba020023ed9e8e17e7d4ecd36f8)
  - Python 3.3.6.amd64: `python-3.3.6.amd64-stackless.msi`_ (21.7 MB) (md5_ 035614d81ff2427af84e0dc52624d506)
  - Python 2.7.9: `python-2.7.9-stackless.msi`_ (18.7 MB) (md5_ 2ce4dcd6d4b22623d98b6e248eda60bc)
  - Python 2.7.9 amd64: `python-2.7.9.amd64-stackless.msi`_ (19.1 MB) (md5_ 74dc63c3eefbe2b87dedcf5c58338ee2)

.. note::
   Until Feb 21th 2015 broken MSI installers for Stackless 2.7.9 were available for
   download. These installers used the same product UUID as the regular C-Python installer and might harm
   an existing C-Python 2.7 installation. The broken files are
   python-2.7.9150-stackless.msi (19566592 bytes, md5_ 8324cef195db0293223a00692fd6abc6) and
   python-2.7.9150.amd64-stackless.msi (20107264 bytes, md5_ 5f63cc791aca1037c190f7d0af9d03a9).
   See `issue 74 <https://bitbucket.org/stackless-dev/stackless/issue/74>`_ for further details.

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


Documentation
==============

========== ================================================ ============ ===================================
 Format	                          File	                       Size     	          MD5 Checksum
========== ================================================ ============ ===================================
  html	        stackless-python-2.7.6-docs-html.zip_	      6.7 Mb	  6f1ea08e9bdfe0b4c11d9655d04e0b17
  html	        stackless-python-2.7.6-docs-html.tar.bz2_     4.3 Mb      6e85595b21ee1e6157e18458c4d32773
  chm	                   python322sl.chm_	                  5.6 Mb      1800da9dd1f0f522817efde6ed9784f9
  chm	                   python279sl.chm_	                  5.9 Mb      8ec553b89b283909ef7b375dcbdd8911
========== ================================================ ============ ===================================

A mirror of these downloads is available on disinterest.org_.
The MD5 checksums listed both here, and on the mirror,
should match.


Archived Downloads
==================

Downloads for older versions of Stackless Python can be found on the `archived downloads`_ page.

.. _`mirrored here`: http://disinterest.org/resource/stackless/binaries/
.. _md5: /wiki/MD5
.. _`stackless-342-export.tar.xz`: http://www.stackless.com/binaries/stackless-342-export.tar.xz
.. _`stackless-336-export.tar.xz`: http://www.stackless.com/binaries/stackless-336-export.tar.xz
.. _`stackless-325-export.tar.bz2`: http://www.stackless.com/binaries/stackless-325-export.tar.bz2
.. _`stackless-325-export.tar.xz`: http://www.stackless.com/binaries/stackless-325-export.tar.xz
.. _`stackless-279-export.tar.xz`: http://www.stackless.com/binaries/stackless-279-export.tar.xz
.. _`packstack.org`: http://packstack.org/stackless/
.. _`stackless3.2_3.2.2-2_amd64.deb`: http://www.stackless.com/binaries/stackless3.2_3.2.2-2_amd64.deb
.. _`stackless2.7_2.7.6-1_amd64.deb`: http://www.stackless.com/binaries/stackless2.7_2.7.6-1_amd64.deb
.. _`stackless2.6_2.6.5-1_amd64.deb`: http://www.stackless.com/binaries/stackless2.6_2.6.5-1_amd64.deb
.. _StaticPython : http://code.google.com/p/pts-mini-gpl/wiki/StaticPython
.. _`stackless-3.4.2-macosx10.8-2015-02-15.dmg` : http://www.stackless.com/binaries/stackless-3.4.2-macosx10.8-2015-02-15.dmg
.. _`stackless-3.3.5-macosx10.7-2014-07-28.dmg` : http://www.stackless.com/binaries/stackless-3.3.5-macosx10.7-2014-07-28.dmg
.. _`stackless-2.7.8-macosx10.9-2014-07-12.dmg` : http://www.stackless.com/binaries/stackless-2.7.8-macosx10.9-2014-07-12.dmg
.. _`stackless-2.7.9-macosx10.7-2015-02-08.dmg` : http://www.stackless.com/binaries/stackless-2.7.9-macosx10.7-2015-02-08.dmg
.. _`stackless-2.6.5-macosx10.5-2010-03-24.dmg`: http://www.stackless.com/binaries/stackless-2.6.5-macosx10.5-2010-03-24.dmg

.. _`python-3.3.6.amd64-stackless.msi` : http://www.stackless.com/binaries/python-3.3.6150.amd64-stackless.msi
.. _`python-3.3.6-stackless.msi` : http://www.stackless.com/binaries/python-3.3.6150-stackless.msi
.. _`python-2.7.9-stackless.msi` : http://www.stackless.com/binaries/python-2.7.9150-stackless.msi
.. _`python-2.7.9.amd64-stackless.msi` : http://www.stackless.com/binaries/python-2.7.9150.amd64-stackless.msi

.. _disinterest.org : http://www.disinterest.org/resource/stackless/
.. _`archived downloads` : /wiki/Archives

.. _`stackless-python-2.7.6-docs-html.zip`: http://www.stackless.com/binaries/doc/stackless-python-2.7.6-docs-html.zip
.. _`stackless-python-2.7.6-docs-html.tar.bz2`: http://www.stackless.com/binaries/doc/stackless-python-2.7.6-docs-html.tar.bz2
.. _`python322sl.chm`: http://www.stackless.com/binaries/doc/python322sl.chm
.. _`python279sl.chm`: http://www.stackless.com/binaries/doc/python279sl.chm
