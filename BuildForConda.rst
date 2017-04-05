How to build Stackless for (Ana-)Conda
======================================

The most important ready to use Python distribution of today is probably
`Anaconda <https://www.continuum.io/anaconda-overview>`_
or its little cousin `Miniconda <https://conda.io/miniconda.html>`_, which is a subset of Anaconda. I'll use the term :dfn:`Conda` to refer to both of them. The vendor of Conda is `Continuum Analytics, Inc. <https://www.continuum.io/>`_.

A Conda installation contains *packages*. Packages come from *channels*. The channel ``defaults`` provides official packages from the vendor. It is possible use other channels to provide additional packages like Stackless. For Stackless two channels are relevant:

#. The channel `stackless <https://anaconda.org/stackless>`_

   It provides a package named ``python``, that contains Stackless-Python and replaces the 
   package 'python' from channel ``defaults``.

#. The channel `conda-forge <https://anaconda.org/conda-forge>`_

   It provides over 2000 packages build by the community project 
   `CONDA-FORGE <https://conda-forge.github.io/>`_. Everybody can contribute build recipes to this project.
   If the recipe gets accepted, the build infrastructure of CONDA-FORGE will build and publish the
   resulting packages. CONDA-FORGE provides its own ``python`` packages.
   Currently we try to get a recipe for Stackless accepted 
   (`pull request <https://github.com/conda-forge/python-feedstock/pull/131>`_).

If you add least one of these channels to your Conda environment, you can use Stackless-Python in your Conda-environment. Because the Stackless Python must be used instead of the regular C-Python, the 
`Conda feature mechanism <https://conda.io/docs/building/meta-yaml.html#id2>`_ 
is used to select the Stackless ``python`` package over the regular ``python`` package. This mechanism requires two packages: a Conda (meta-) package tracks a feature with a certain name. This causes the Conda package
manager to prefer packages which provide the feature over packages without the feature.
For Stackless we provide the meta-package ``stackless``, which tracks the feature named ``stackless``. Our ``python``-packages provide the feature ``stackless``.

Building the meta package `stackless <https://anaconda.org/stackless/stackless>`_
---------------------------------------------------------------------------------

This package is trivial, because it does nothing but tracking the feature ``stackless``. There is no need to change or rebuild this package. The build recipe is included into the package archives.

Building the package `python <https://anaconda.org/stackless/python>`_
----------------------------------------------------------------------

This documentation assumes, that you are familiar with the 
`Conda build instructions <https://conda.io/docs/building/recipe.html>`_.

Because the Stackless ``python`` package is a drop in replacement for the ``python`` package from Continuum, it is very important to use a build procedure, that creates a comparable result. Fortunately Continuum publishes build instructions on GitHub. The project `github.com/ContinuumIO/anaconda-recipes <https://github.com/ContinuumIO/anaconda-recipes>`_ contains `instructions in README.md <https://github.com/ContinuumIO/anaconda-recipes/blob/master/README.md>`_ and the recipes for Python (subdirectories ``python-X.Y``).
I forked `github.com/akruis/anaconda-recipes <https://github.com/ContinuumIO/anaconda-recipes>`_ and modified the recipe for Python 2.7 to use Stackless Python 2.7. The `modified recipe <https://github.com/akruis/anaconda-recipes/tree/stackless/python-2.7>`_ is in the new branch stackless. Once Stackless has moved to github too (see issue #118), we create repository, that belongs to the Stackless project.

Building on Linux
'''''''''''''''''

I used a docker host and followed the instructions from Continuum to set up the container. I extracted the
shell scripts from `build64.zip <https://github.com/ContinuumIO/docker-images/blob/master/conda_builder_linux/build64.zip>`_. Then I run the following commands::

    $ git clone https://github.com/akruis/anaconda-recipes.git
    $ ( cd anaconda-recipes && git checkout stackless )
    $ start the container, mount the recipe dir
    $ ./start_cpp98*.sh -v anaconda-recipes/python-2.7:/home/dev/code
    The container should start with a bash shell
    $ conda config --set add_pip_as_python_dependency False
    $ conda config --add channels stackless
    $ conda update --all --yes
    The next command builds the recipe
    $ conda build code
    Upload the result to anaconda.org/stackless
    $ anaconda login --username stackless
    $ anaconda upload /opt/miniconda/conda-bld/linux-64/python-2.7.13-stackless_0.tar.bz2


Building on Windows
'''''''''''''''''''

#. Get a suitable build host with VS2008 installed
#. Install/unpack the Stackless MSI installer as ``\Pythons\2.7.13-32-slp`` for 32bit Stackless 2.7.13
   or ``\Pythons\2.7.13-64-slp`` for 64bit Stackless 2.7.13.
#. Install Miniconda2 (either 32bit or 64bit for building a 32/64 package)
#. Update conda and install the following conda packages::
    
   > conda update --all --yes
   > conda install anaconda-client conda-build cio-bt

#. Get the recipe::

   > git clone https://github.com/akruis/anaconda-recipes.git
   > cd anaconda-recipes
   > git checkout stackless

#. Build the recipe::

   > conda build python-2.7

#. Upload the result to anaconda.org/stackless