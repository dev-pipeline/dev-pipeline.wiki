This list is not exhaustive, but is intended to cover the high points.
For a full list of changes, check `the corresponding project`_.

New Features
------------
* dev-pipeline supports a `plugin system`_.  Tooling that had built in
  support in the 0.1.x releases (i.e., git_, cmake_, and all commands)
  has been moved to plugins.
* :code:`dev-pipeline build-order` learned to generate dependency graphs
  based on layered architecture.  Components are organized into layers
  automatically based on their dependencies; a component is only
  permitted to depend on components at a lower layer.


Enhancements
------------
* :code:`dev-pipeline build-order` will highlight circular dependencies
  in red when using a graph-style method (:code:`graph` and
  :code:`layer`).


.. _cmake: https://github.com/dev-pipeline/dev-pipeline-cmake
.. _git: https://github.com/dev-pipeline/dev-pipeline-git
.. _plugin system: Plugin%20System
.. _the corresponding project: https://github.com/orgs/dev-pipeline/projects/1
