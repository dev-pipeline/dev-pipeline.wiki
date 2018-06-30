Writing a plugin for source control is straightforward.  After setting
up your plugin's directory structure properly (see `Plugin System`_),
add the following function to your plugin's :code:`__init__.py`:

.. code:: python3

    def get_scms():
        return {
            "git": _make_git
        }

The :code:`get_scms` function should :code:`return` a dictionary with
the following properties:

* Each key should be a string that corresponds to a valid value from a
  :code:`build.config`.  This can be any string you want, but it must be
  unique across all supported SCMS.
* Each value should be a `Creation Function`_.


Creation Function
-----------------
A creation function is responsible for creating and :code:`return`ing an
intance of something that meets `SCM :code:`class` Requirements`_.  The
function signature should look like this:

.. code:: python3

    def _make_git(current_target, common_wrapper):
        return GitScm()

* :code:`current_target` is a configuration object that has all settings
  for the component being processed.  You're not expected to query this
  yourself, but instead pass it to internal dev-pipeline functions.
* :code:`common_wrapper` is a helper function to create SCM
  :code:`class`\ es that *only* need to execute programs.

If your SCM meets these requirements, using :code:`common_wrapper` saves
significant effort, and automatically provides support for things like
multiple executors.


SCM :code:`class` Requirements
------------------------------
A trivial but compatible :code:`class` implementation looks like this:

.. code:: python3

    class NothingScm:
        def checkout(self, repo_dir):
            pass

        def update(self, repo_dir):
            pass

* :code:`checkout` is responsible for getting the latest sources.  It
  should *not* modify the working copy unless necessary; for distributed
  tools, this would be the moral equivalent to :code:`git fetch` or
  :code:`hg pull`.
* :code:`update` is responsible for updating the working copy with the
  appropriate revision.  For distributed tools, this function should
  perform :code:`git checkout` or :code:`hg update`.


Example
-------
An example for review is `dev-pipeline-git`_.  This plugin leverages some
helper code to parse configuration and support any executor.


.. _dev-pipeline-git: https://github.com/dev-pipeline/dev-pipeline-git
.. _Plugin System: Plugin%20System
