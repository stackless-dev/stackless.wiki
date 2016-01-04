===============
Release Process
===============

This page is intended to document the release process of Stackless Python.

Checklist
=========

1. Run the Python standard library unit tests with CPython to get a base line.
1. Compile with STACKLESS_OFF, run Python standard library unit tests.
1. Compile with STACKLESS.
1. Run the Python standard library unit tests with debug and regular builds.
1. Run the Stackless Python unit tests with debug and regular builds.
1. If compiling and running on Windows, repeat on Linux.
1. Update Stackless/changelog.txt: add the release date, add missing changes.
1. Tag the release.
1. Push to bitbucket.
1. Push the branch to hg.python.org.  *This step should be obsoleted when the bitbucket repo goes public.*
1. Generate a tarball using Anselm's zip archive generation script in ``stackless/Stackless/Tools/create_source_archive.sh``.
   See below for details.
1. Upload to stackless.com/binaries/.
1. Find someone to generate the 32 & 64 bit msi installers. Anselm can do that.
1. Find someone to generate the MacOS installer.  Do not block on this step if not possible.
1. Announce.


Details
=======

How to Create a Stackless Python Source Code Archive
----------------------------------------------------

Unfortunately it is not enough to simply run ``hg archive ...``. The reason is, that the archive contains a
few generated files together with their source files:

* ``Include/Python-ast.h``
* ``Python/Python-ast.c``

Sources are in ``Parser/``.

Building theses files requires Python itself; a classical chicken and eggs problem.
Therefore it is essential that the timestamps of generated files are newer that the
timestamps of their sources after unpacking the source archive.
This requires not only to touch generated files prior to packaging but also to control the order
of archive members.

Use the script `stackless/Stackless/Tools/create_source_archive.sh <https://bitbucket.org/stackless-dev/stackless/src/9f2a496e6ba2cf9680e357451a8d75821d0ebb72/Stackless/Tools/create_source_archive.sh?at=2.7-slp>`_ to create a source archive.
