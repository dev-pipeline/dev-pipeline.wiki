This list is not exhaustive, but is intended to cover the high points.
For a full list of changes, check `the corresponding project`_.

New Features
------------
* dev-pipeline learned to sanitize configurations.  Any plugin can provide
  checks (performed at configuration-time) to detect potential problems
  earlier.  Most of the existing tooling added sanitizer checks.
* dev-pipeline can find the folder location of build artifacts and provide
  the information as key/value pairs.  This makes it easier to handle
  scenarios where dependent packages need build-specific data (e.g., a
  CMake project that installs configuration to either :code:`lib` or
  :code:`lib64` depending on the host).


Enhancements
------------
* dev-pipeline is much more generic internally when dealing with
  configurations.  This has no impact when dealing with dev-pipeline tooling,
  but this permits tooling built on dev-pipeline can provide alternate
  mechanisms to configure a project.
* Components without scm or build steps can omit those keys entirely.  Instead
  of crashing during those steps, dev-pipeline will emit a warning and move on.
  The warning can be silenced by explicitly setting the appropriate key to
  :code:`nothing`.


Changes
-------
* Tool-specific keys have are all prefixed with their tool name now (e.g.,
  :code:`build` was renamed to :code:`build.tool`).  The old names will
  continue to work, but sanitizer warnings will be emitted.  The reasoning
  with this change is to make it easier for end-users to use most
  non-prefixed names for their own needs.

  If a config file needs to be used with multiple versions of dev-pipeline,
  one value can reference the other (e.g., :code:`build = ${build.tool}`).
  If both the old and the new keys are listed, the new will take priority.


.. _the corresponding project: https://github.com/orgs/dev-pipeline/projects/2
