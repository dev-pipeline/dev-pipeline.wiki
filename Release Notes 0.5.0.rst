This list is not exhaustive, but is intended to cover the high points.
For a full list of changes, check `the corresponding project`_.

Enhancements
------------
* Component dependencies are now task-specific instead of using the
  same dependency list for every task.  This also permits tooling to use
  more fine-grained dependency tracking than was previously possible,
  including dependencies across tasks.


Changes
-------
* The internal command types (:code:`Command`, :code:`TargetCommand`,
  and :code:`TaskCommand`) have been redesigned to enhance reentrancy;
  instead of modifying state in instances of these classes, state is
  passed as arguments to overriden methods.  This should make it simpler
  to use the class specializations in other projects.
* The old method of specifying dependencies (e.g., :code:`depends = foo`)
  no longer works.  If your project configuration needs to work with
  multiple versions of dev-pipeline, alias one of the new keys (e.g.,
  :code:`depends = ${depends.build}`).  To assist with the migration, new
  sanitizers have been added and will run automatically after upgrading.


.. _the corresponding project: https://github.com/orgs/dev-pipeline/projects/4
