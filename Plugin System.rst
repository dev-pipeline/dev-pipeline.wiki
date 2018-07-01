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
Writing plugins is designed to be simple.  Every plugin should live in
the :code:`devpipline_plugins` package, in a layout similar to this:

::

    devpipeline_plugins/
        your_plugin/
            __init__.py
    setup.py

The name of your plugin (in this case, :code:`your_plugin`) doesn't
matter, but it must be unique on any installed system.  A good naming
convention is to simply use the name of whatever tool you're adding
support for (e.g., :code:`bzr` or :code:`meson`).

All the hooks into dev-pipeline need to be in :code:`__init__.py`.
Because new types of plugins may be supported in the future, good
practice suggests putting *only* the necessary functions and variables
in thsi file, and keeping the actual functionality your plugin provides
elsewhere.

The :code:`setup.py` has additional requirements because
:code:`devpipeline_plugins` is a namespace package.  In short, you'll
need to explicitly list your package instead of depending on
:code:`find_packages`.

.. code:: python3

    #!/usr/bin/python3

    from setuptools import setup

    setup(
        name="dev-pipeline-your-plugin",
        version="1.14.7",
        packages=['devpipeline_plugins.you_plugin'],

        # plugin support wasn't available until dev-pipeline-0.2.0
        install_requires=[
            'dev-pipeline >= 0.2.0'
        ],

        author="Your name",
        description="Your description"
        license="Your license",
        url="http://your-wesite.com"
    )


Your plugin will need to write a function for dev-pipeline to call.
For information about these functions (they differ based on the type of
pluign), please see the appropriate guide:

* `Writing SCM Plugins`_
* `Writing Builder Plugins`_


Installing Pluigns
------------------
dev-pipeline will detect any plugin installed in under the
:code:`devpipeline_plugins` package; provided its available to the python
installation that's executing dev-pipeline, no further actions are
required to make the plugin available.


.. _version 0.2.0: Release%20Notes%200.2.0
.. _Writing SCM Plugins: Writing%20SCM%20Plugins
.. _Writing Builder Plugins: Writing%20Builder%20Plugins
