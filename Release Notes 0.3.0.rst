This list is not exhaustive, but is intended to cover the high points.
For a full list of changes, check `the corresponding project`_.

New Features
------------
* dev-pipeline learned to sanitize configurations.  Any plugin can provide
  checks (performed at configuration-time) to detect potential problems
  earlier.  Most of the existing tooling added sanitizer checks.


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


.. _the corresponding project: https://github.com/orgs/dev-pipeline/projects/2
