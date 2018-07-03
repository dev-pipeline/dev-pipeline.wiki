Writing a plugin for source control or builders is straightforward.
You'll need to write a :code:`class` (details are below) that implements
the tooling, as well as a function that instantiates your :code:`class`.

The function for both source control and builders takes two arguments:

* :code:`current_config`, an internal type that stores configuration
  about the current component as well as the entire project.  This is
  intended to be a black box, and should be passed to internal functions
  that require it.  **It's internal structure is not guaranteed to remain
  stable**.
* :code:`common_wrapper`, a function to build types that are well-
  behaved.  If your :code:`class` can express its functionality entirely
  through executing zero or more programs, :code:`common_wrapper`
  provides automatic integration with helper code (e.g., executors and
  error handling).


:code:`class` Requirements
--------------------------
Tooling must support a common interface, whether leverage
:code:`common_wrapper` or not.


SCM :code:`class` Requirements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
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


Builder :code:`class` Requirements
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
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


Leveraging :code:`common_wrapper`
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
If using :code:`common_wrapper`, write a :code:`class` like normal, but
instead of executing work each function should :code:`return` a list of
named arguments dev-pipeline should use with the :code:`subprocess`
module.  A snippet from the `git plugin`_ (line 90) looks like this:

.. code:: python3

    def update(self, repo_dir):
        """This function updates an existing checkout of source code."""
        rev = self._args.get("revision")
        if rev:
            return [{
                "args": [
                    'git',
                    'checkout',
                    rev
                ],
                "cwd": repo_dir
            }] + _ff_command(rev, repo_dir)
        return None

Your functions are free to :code:`return` as many argument blocks as you
want, with each dictionary holding as many named arguments as you
require.


Example
-------
An example for review is `dev-pipeline-cmake`_.  This plugin leverages
some helper code to parse configuration and support any executor.


.. _dev-pipeline-cmake: https://github.com/dev-pipeline/dev-pipeline-cmake
.. _git plugin: https://github.com/dev-pipeline/dev-pipeline-git/blob/46e91d56516c16b8f3cc3e5d7819e0d4c78fab0a/lib/devpipeline_git/git.py
.. _Plugin System: Plugin%20System
