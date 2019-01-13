This list is not exhaustive, but is intended to cover the high points.
For a full list of changes, check `the corresponding project`_.

New Features
------------
* dev-pipeline has rudimentary support for importing packages_.  This should
  make it easier to use third-praty components (e.g., GTest) in many projects.


Enhancements
------------
* Configuration modifiers (i.e., profiles and overrides) are applied at
  configuration time, not when commands are run.  This slows down
  configuration, but should make commands run more quickly.
* Many configuration options support list syntax now.  This is especially
  useful when dealing with enviornment variables since dev-pipeline will use
  the proper separator without needing to add it to configuration files.
* Early support for Windows/Visual Studio in the CMake plugin.  This was
  sufficient to complete a full build of a dev-pipeline project, in both
  debug and release builds.
* The git plugin learned new sanitizers; if a component uses git but doesn't
  specify a uri or revision, a warning will be emitted during project
  configuration.


Changes
-------
* When calling functions provided by plugins, dev-pipeline uses named
  arguments; *plugins are required to use the same argument names*.

  The rationale here is related to package management; the scm tool tries to
  use a common location for source checkouts, and this required an API change
  in the SCM plugins.  To make it easier to manage API changes, plugins have
  been updated to take :code:`**kwargs` in all their functions, leaving a
  transition window to update plugins to use new APIs.
* dev-pipeline sources are formatted using black_.


.. _black: https://github.com/ambv/black
.. _packages: Packages
.. _the corresponding project: https://github.com/orgs/dev-pipeline/projects/3
