dev-pipeline added a plugin system in `version 0.2.0`_.  The plugin
system offers several advantages over the previous architecture.

* Source control and build tools were handled using a Python dictionary,
  meaning adding new tools required modifying entries in that dictionary.
  With plugins, new tools can be added by developers without having to
  integrate with upstream.
* Adding a feature or fixing a bug in one of the tools requires rolling
  out a new version of dev-pipeline.  Using plugins means different tools
  can follow their own release cycles.


Writing Plugins
---------------
Writing plugins is designed to be simple.  Plugin functionality is
exposed leverage the :code:`entry_points` feature from the
:code:`setuptools` package.  An example that exposes one SCM tool and one
builder tool looks like this:

.. code:: python3

    entry_points={
        'devpipeline.builders': [
            'nothing = devpipeline.build:_nothing_builder',
        ],

        'devpipeline.scms': [
            'nothing = devpipeline.scm:_nothing_scm',
        ]
    },

Your plugin will need to write a function for dev-pipeline to call.
For information about these functions (they differ based on the type of
pluign), please see the appropriate guide:

* `Writing SCM or Builder Plugins`_

The package and module for your plugin don't matter, outside of normal
Python naming and packing requirements.  Officially supported tools
follow the pattern :code:`devpipeline_*`, but this is only a naming
convention and not a requirement.


Installing Pluigns
------------------
dev-pipeline will detect any plugin installed with valid
:code:`entry_points` values; no further action is required to make the
plugin available.


.. _version 0.2.0: Release%20Notes%200.2.0
.. _Writing SCM or Builder Plugins: Writing%20SCM%20or%20Builder%20Plugins
