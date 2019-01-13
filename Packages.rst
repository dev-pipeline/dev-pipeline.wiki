**This information is based on the 0.4.0 release of dev-pipeline.  These
instructions are likely to change as more package management features are
added.  In addition, some of the rough edges should be sanded down in
future releases.**

dev-pipeline has limited support for package management.  Using packages
can simplify project configuration as third-party components (third-party
including open source packges your project consumes) can be defined in a
single location and used in many projects.  This is especially useful for
packages like testing frameworks that are used in many projects.


Creating a Package
------------------
Each packages is stored in its own folder under
:code:`~/.dev-pipeline.d/packages.d`.  The folder structure can be as deep
as necessary, so organizing packages by category or vendor is possible.

Within the packge folder, create a file called :code:`versions.conf`.
These will look similar to :code:`build.conf` files, and in fact all the
same options are supported.  The big difference is that instead of
declaring components, each section declares a version of the imported
package.

An example for GTest_ looks like this:

.. code:: ini

    [DEFAULT]
    scm.tool = git
    build.tool = cmake
    git.uri = https://github.com/google/googletest
    cmake.args =
        -DBUILD_SHARED_LIBS=ON

    [1.8.0]
    git.revision = release-1.8.0
    build.artifact_paths =
        include=gtest.h
    dep_args =
        -DGTEST_ROOT=${dp.build.artifact_path.include}/../..

    [1.8.1]
    git.revision = release-1.8.1
    build.artifact_paths =
        cmake=GTestConfig.cmake
    dep_args =
        -DGTest_DIR=${dp.build.artifact_path.cmake}

Note the use of :code:`DEFAULT`; the options listed in
:code:`versions.conf` are local to the imported packages and don't affect
other components in a project.


Using Packages
--------------
Using a package requires changing your project's :code:`build.config`.
Create a component with a single key (:code:`import`) whose value is the
package name and version separated with a colon.  Our GTest example looks
like this:

.. code:: ini

    [gtest]
    import = gtest:1.8.1

The package name should match the path under
:code:`~/.dev-pipeline.d/packages.d`.

Any build-specific options (e.g., profiles and overrides) are applied
to imported packages.

When possible, checkouts and builds will be shared across projects.


Limitations and Future Work
---------------------------
* If an imported package has dependencies, they'll need to be listed in
  your project's :code:`build.conig`.  Automatically importing
  dependencies of imported packages will come eventually, but isn't ready
  yet.
* Support automatic version predicate matching.  For example:

  .. code:: ini

    [foo]
    depends =
        >foo:1.2.3,
        <foo:2.0.0

    [bar]
    depends =
        !=foo:1.5.0

  The above example should find the latest version of :code:`foo` that
  meets all predicates.  This feature won't be complete until the
  predicate matching propagates through imported packages as well.
* Add some form of managaing the packages directory.  This will probably
  be a wrapper around scm tooling, but needs to be thought through properly.


.. _GTest: https://github.com/google/googletest
