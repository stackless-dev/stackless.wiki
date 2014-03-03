This page is intended to document the release process of Stackless Python.

## Checklist ##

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
1. Generate a tarball using Anselm's zip archive generation script. *This script needs to be checked in, perhaps where @krisvale checked in the bat.*
1. Upload to stackless.com/binaries/.
1. Find someone to generate the 32 & 64 bit msi installers. Anselm can do that.
1. Find someone to generate the MacOS installer.  Do not block on this step if not possible.
1. Announce.
