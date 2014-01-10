This page is intended to document the release process of Stackless Python.

## Checklist ##

1. Run the Python standard library unit tests.
1. Run the Stackless Python unit tests.
1. Tag the release.
1. Push to bitbucket.
1. Push the branch to hg.python.org.  *This step should be obsoleted when the bitbucket repo goes public.*
1. Generate a tarball using Anselm's zip archive generation script. *This script needs to be checked in, perhaps where @krisvale checked in the bat.*
1. Upload to stackless.com/binaries/.
1. Find someone to generate the 32 & 64 bit msi installers.
1. Find someone to generate the MacOS installer.  Do not block on this step if not possible.
1. Announce.
