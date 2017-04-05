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

Building the meta package `stackless <https://anaconda.org/stackless/python>`_
------------------------------------------------------------------------------

This documentation assumes, that you are familiar with the 
`Conda build instructions <https://conda.io/docs/building/recipe.html>`_.

Because the Stackless ``python`` package is a drop in replacement for the ``python`` package from Continuum, it is very important to use a build procedure, that creates a comparable result. Fortunately Continuum publishes build instructions on GitHub. The project `anaconda-recipes <https://github.com/ContinuumIO/anaconda-recipes>`_ contains `instructions in README.md <https://github.com/ContinuumIO/anaconda-recipes/blob/master/README.md>`_ and the recipes for Python (subdirectories ``python-X.Y``).