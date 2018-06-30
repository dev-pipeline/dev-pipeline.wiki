Writing a plugin for a build tool is straightforward.  After setting
up your plugin's directory structure properly (see `Plugin System`_),
add the following function to your plugin's :code:`__init__.py`:

.. code:: python3

    def get_builders():
    return {
        "cmake": _make_cmake
    }


The :code:`get_builders` function should :code:`return` a dictionary with
the following properties:

* Each key should be a string that corresponds to a valid value from a
  :code:`build.config`.  This can be any string you want, but it must be
  unique across all supported builders.
* Each value should be a `Creation Function`_.


Creation Function
-----------------
A creation function is responsible for creating and :code:`return`ing an
intance of something that meets `Builder :code:`class` Requirements`_.
The function signature should look like this:

.. code:: python3

    def _make_cmake(current_target, common_wrapper):
        return CMakeBuilder()

* :code:`current_target` is a configuration object that has all settings
  for the component being processed.  You're not expected to query this
  yourself, but instead pass it to internal dev-pipeline functions.
* :code:`common_wrapper` is a helper function to create SCM
  :code:`class`\ es that *only* need to execute programs.

If your Builder meets these requirements, using :code:`common_wrapper`
saves significant effort, and automatically provides support for things
like multiple executors.


Builder :code:`class` Requirements
----------------------------------
A trivial but compatible :code:`class` implementation looks like this:

.. code:: python3

    class NothingBuilder:
        def configure(self, src_dir, build_dir):
            pass

        def build(self, build_dir):
            pass

        def install(self, build_dir, path):
            pass

* :code:`configure` should configure a build directory from a soruce
  directory.  For commonly used tools, this function should call
  something like :code:`cmake` or :code:`configure`.  :code:`src_dir` is
  the filesystem path with a component's source code, and
  :code:`build_dir` is the filesystem path where build configuration and
  artifacts should be stored.  **There is no guarantee :code:`build_dir`
  is empty**.
* :code:`build` should build a configured project.  :code:`build_dir` is
  a path to an already configured build directory.  **This function may
  be called even if nothing in a project is out of date**.
* :code:`install` should install build artifacts.  :code:`build_dir` is
  the filesystem path to a built project, and :code:`path` is the
  destination build artifacts should be installed.  This function will
  only be called if a component hasn't disabled installation.


Example
-------
An example for review is `dev-pipeline-cmake`_.  This plugin leverages
some helper code to parse configuration and support any executor.


.. _dev-pipeline-cmake: https://github.com/dev-pipeline/dev-pipeline-cmake
.. _Plugin System: Plugin%20System
