===============
About Stackless
===============

.. note:: Technical problems during a system upgrade of www.stackless.com caused the
   loss of the trac database. Since then www.stackless.com was down.

   Because the current development activities have been moved to Bitbucket, Christian Tismer and I decided
   not to rebuild the trac-installation on www.stackless.com. Instead we will use this wiki.
   Fortunately www.archive.org has a recent copy of stackless, even including most sources.
   I extracted all relevant files from www.archive.org and made them available as
   https://bitbucket.org/stackless-dev/stackless/downloads/pre2016_stackless.com_from_archive.org.tar.bz2

   Now we're recreating the content of www.stackless.com here.


An introduction for newcomers
=============================

Stackless Python is an enhanced version of the
Python_ programming language. It allows programmers
to reap the benefits of thread-based programming
without the performance and complexity problems
associated with conventional threads. The microthreads
that Stackless adds to Python are a cheap and
lightweight convenience which can if used properly,
give the following benefits:

  - Improved program structure.
  - More readable code.
  - Increased programmer productivity.

Features
--------

For all the convenience gained through using Stackless,
there is really only a minimal amount of functionality
exposed through the stackless module. You can get
more familiar with these aspects by reading the
information provided in the following pages:

  - `Microthreads <Tasklets>`_: tasklets wrap functions allowing
    them to be launched as microthreads.
  - `Channels <Channels>`_ channels can be used for
    bidirectional communication between tasklets.
  - `Scheduling <Scheduling>`_ a round robin scheduler is built
    in. It can be used to schedule tasklets either
    cooperatively or preemptively.
  - `Serialisation <Pickling>`_: tasklets can be serialised to disk
    through pickling for later resumption of execution.

Further reading material
------------------------

  - `FAQ <FAQ>`_ frequently asked questions.
  - Examples_: useful or descriptive pieces of code that
    shows Stackless functionality in use.
  - `Idioms <Idioms>`_ common patterns in using Stackless
    Python in code.
  - `Applications <Applications>`_ some of the businesses and
    projects that Stackless Python has been used by.

Getting started
===============

Downloads
---------

Our `download page <Download>`_ provides released source archives
and a few pre-compiled installers [*]_. Alternatively you fetch the latest
source from this `Mercurial <Mercurial>`_ repository.

If you need to compile your own copy from source, simply follow the instructions
in the README file of the source code. The installation process doesn't differ
from regular C-Python.

Learning to use Stackless
-------------------------

There are currently five main places that you can look
for information on how to use Stackless:

  - The documentation: `2.7.13 <http://stackless.readthedocs.org/en/v2.7.13-slp/>`_, `3.2.5 <http://stackless.readthedocs.org/en/v3.2.5-slp/>`_, `3.3.5 <http://stackless.readthedocs.org/en/v3.3.5-slp/>`_, `3.4.3 <http://stackless.readthedocs.io/en/3.4-slp/>`_
  - The tutorial "`Introduction to Concurrent Programming with Stackless Python`_",
    written by Grant Olson. [*]_
  - The mailing list archives_.

Please feel free to email the `mailing list`_ with any
questions you may have or to ask in the `IRC <IRC>`_ room.

Very old and outdated documentation can also be found on the
`original Stackless site`_ and in the paper `Continuations and Stackless Python <http://www.stackless.com/spcpaper.htm>`_.

Stackless Development
=====================

If you found a `bug <https://bitbucket.org/stackless-dev/stackless/issues?status=new&status=open>`_,
want to `browse the source code <https://bitbucket.org/stackless-dev/stackless/src>`_,
or have a `pull request <https://confluence.atlassian.com/display/BITBUCKET/Work+with+pull+requests>`_,
have a look at the `Stackless project page <https://bitbucket.org/stackless-dev/stackless>`_
at Bitbucket.

If you are a Stackless core developer, you may be interested in the following pages:

1. `Release Process <Release Process>`_


Support Stackless!
==================

Developing Stackless into a rock solid basis for applications
is a lot of hard work and it needs more `Sprints <Sprints>`_ and
much of my personal time. You can help me by sending money.
The more money I get for working on Stackless, the more I
can reduce work on other projects, since I have to feed a
big family.

A number of people said that they would like to sponsor me
with a little amount if it were easy to do. Therefore, I
signed up with PayPal, where you can send your contribution
quite easily:

.. raw:: html

   <form action="https://www.paypal.com/cgi-bin/webscr" method="post">
     <input type="hidden" name="cmd" value="_xclick"/>
     <input type="hidden" name="business" value="tismer@tismer.com"/>
     <input type="hidden" name="item_name" value="Stackless Sprint"/>
     <input type="hidden" name="no_shipping" value="1"/>
     <input type="hidden" name="return" value="http://www.stackless.com/wiki/Thanks"/>
     <input type="hidden" name="cancel_return" value="http://www.stackless.com/"/>
     <input name="submit" type="image"
       src="/chrome/site/img/logo_small.png"
       alt="Make payments with PayPal - it's fast, free and secure!" align="middle" width="61" height="50" border="0"/>
            <span class="style6">&lt;- please click here for PayPal!</span>
   </form><br/>

Please enter a note whether you would like to be listed
on the sponsorship page. Thanks in advance!

Acknowledgements
================

I wish to thank Michael Hudson, Sam Rushing and Will
Ware for their help on the Linux build and for their
valuable input. Just van Rossum and Mike Fletcher for
working with Will on the Microthreads. Stephen R. Figgins
and David Mertz for their articles, and Cameron Laird
for preparing even an article series. Gordon McMillan
for his nice introduction, and for not yet writing the
PEPs (you know what I mean :), CCPGames_ for their
ongoing sponsorship, IronPort_ for hiring me part-time,
Bernd Rinn for building RPM files, all the many other
which I forgot to add to this page...

\... and Guido van Rossum for still not sending the
Spanish Inquisition.

.. [*] Many years ago we used to provide precompiled binaries, suitable to
     install over those in your existing Python installation. This installation
     method is now deprecated.

.. [*] The original site is offline, the link points to a copy at the `Internet Archive Wayback Machine`_.

.. _Examples : https://bitbucket.org/stackless-dev/stacklessexamples/overview

.. The original site is no longer available: http://www.grant-olson.net/python/intro-to-stackless-python
.. _`Introduction to Concurrent Programming with Stackless Python` : http://web.archive.org/web/20071001004937/http://members.verizon.net/olsongt/stackless/why_stackless.html
.. _`Internet Archive Wayback Machine` : https://archive.org/web/

.. _archives : http://www.stackless.com/pipermail/stackless
.. _`mailing list` : http://www.stackless.com/mailman/listinfo/stackless
.. _`original Stackless site`: http://zope.stackless.com/index_old.htm
.. _Python : http://www.python.org/
.. _CCPGames : http://www.ccpgames.com/
.. _IronPort : http://www.ironport.com/