===============
About Stackless
===============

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
nformation provided in the following pages:

  - `Microthreads <Tasklets.rst>`_: tasklets wrap functions allowing
    them to be launched as microthreads.
  - `Channels <Channels.rst>`_ channels can be used for
    bidirectional communication between tasklets.
  - `Scheduling <Scheduling.rst>`_ a round robin scheduler is built
    in. It can be used to schedule tasklets either
    cooperatively or preemptively.
  - `Serialisation <Pickling.rst>`_: tasklets can be serialised to disk
    through pickling for later resumption of execution.

Further reading material
------------------------

  - `FAQ`:trac:: frequently asked questions.
  - Examples_: useful or descriptive pieces of code that
    shows Stackless functionality in use.
  - `Idioms`:trac:: common patterns in using Stackless
    Python in code.
  - `Applications`:trac:: some of the businesses and
    projects that Stackless Python has been used by.

Getting started
===============

Installation
------------

You either need to compile your own copy from the source
code in the `Mercurial`:trac: repository or alternatively
obtain a provided `precompiled binaries`_, especially if
you use Microsoft Windows, to install over those in your
existing Python installation.

Learning to use Stackless
-------------------------

There are currently five main places that you can look to
for information on how to use Stackless:

  - The documentation: `2.7.9 <http://stackless.readthedocs.org/en/v2.7.9-slp/>`_, `3.2.5 <http://stackless.readthedocs.org/en/v3.2.5-slp/>`_, `3.3.5 <http://stackless.readthedocs.org/en/v3.3.5-slp/>`_, `latest <https://stackless.readthedocs.org/>`_
  - The tutorial "`Introduction to Concurrent Programming with Stackless Python`_",
    written by Grant Olson. [mirror_]
  - The mailing list `archives`_.

Please feel free to email the `mailing list`_ with any
questions you may have or to ask in the `IRC`:trac: room.

Old documentation can also be found on the
`original Stackless site`_.

Stackless Development
=====================

If you found a `bug <https://bitbucket.org/stackless-dev/stackless/issues?status=new&status=open>`_,
want to `browse the source code <https://bitbucket.org/stackless-dev/stackless/src>`_,
or have a `pull request <https://confluence.atlassian.com/display/BITBUCKET/Work+with+pull+requests>`_,
have a look at the `Stackless project page <https://bitbucket.org/stackless-dev/stackless>`_
at Bitbucket.


Support Stackless!
==================

Developing Stackless into a rock solid basis for applications
is a lot of hard work and it needs more `Sprints`:trac: and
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

... and Guido van Rossum for still not sending the
Spanish Inquisition.

.. _Microthreads : /wiki/Tasklets
.. _Serialisation : /wiki/Pickling
.. _Examples : http://code.google.com/p/stacklessexamples/wiki/StacklessExamples
.. _`Introduction to Concurrent Programming with Stackless Python` : http://www.grant-olson.net/python/intro-to-stackless-python
.. _mirror : http://web.archive.org/web/20071001004937/http://members.verizon.net/olsongt/stackless/why_stackless.html
.. _archives : http://www.stackless.com/pipermail/stackless
.. _`mailing list` : http://www.stackless.com/mailman/listinfo/stackless
.. _`original Stackless site`: http://zope.stackless.com/index_old.htm
.. _Python : http://www.python.org/
.. _`precompiled binaries`: /wiki/Download
.. _CCPGames : http://www.ccpgames.com/
.. _IronPort : http://www.ironport.com/
