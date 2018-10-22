CMake_ is a cross-platform build-system generator primarily designed for
C and C++ projects.  It's become the de-facto standard for C and C++
builds, especially when portability is desired.

dev-pipeline provides built-in support for CMake projects.


Best Practices
--------------
When developing a pacakge, there are some methods you can use to improve
integration with dev-pipeline.

Avoid Hard-Coding Platform-Dependent Paths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
A simple example is when installing package configuration files (e.g.,
:code:`export` stuff), use generic paths.  For example, find_package_
searches the following locations by default:

.. code::

    <prefix>/                                                       (W)
    <prefix>/(cmake|CMake)/                                         (W)
    <prefix>/<name>*/                                               (W)
    <prefix>/<name>*/(cmake|CMake)/                                 (W)
    <prefix>/(lib/<arch>|lib|share)/cmake/<name>*/                  (U)
    <prefix>/(lib/<arch>|lib|share)/<name>*/                        (U)
    <prefix>/(lib/<arch>|lib|share)/<name>*/(cmake|CMake)/          (U)
    <prefix>/<name>*/(lib/<arch>|lib|share)/cmake/<name>*/          (W/U)
    <prefix>/<name>*/(lib/<arch>|lib|share)/<name>*/                (W/U)
    <prefix>/<name>*/(lib/<arch>|lib|share)/<name>*/(cmake|CMake)/  (W/U)

If your projects install to a folder that your local system may tweak
(e.g., :code:`lib` could become :code:`lib64` on a 64-bit Unix system),
use the :code:`build.artifact_paths` feature.  This avoids portability
issues, both on different operating systems and while cross-compiling.


Include Dependent CMake Flags in each Pacakge
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
For every package that's designed to be consumed (i.e., anything that
:code:`export`\ s its targets), add an extra variable in the package
definition with any necessary flags.  For example:

.. code:: ini

    [fmtlib]
    git.uri = https://github.com/fmtlib/fmt
    git.revision = 5.2.1
    build.artifact_paths =
        cmake_path=fmt-targets.cmake
    dep_args =
        -Dfmt_DIR=${dp.build.artifact_path.cmake_path}

This makes it easy for dependent pacakges to reference
:code:`${dep_args}` instead.

.. code:: ini

    [fmtdemo]
    depends =
        fmtlib
    cmake.args =
        ${fmtlib:dep_args}


Let CMake Manage Compilation Flags
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Since dev-pipeline makes it easy to have multiple builds with different
compilers, let it pass the appropriate flags using profiles_.  This lets
CMake do its job, and you declare the flags in one file that's used across
projects.

A subset of your :code:`profiles.conf` may look like this:

.. code:: ini

    [debug]
    cmake.cflags.debug.append = -ggdb3 -O0
    cmake.cxxflags.debug.append = ${cmake.cflags.debug.append}
    cmake.build_type.override = Debug

    [iterator-debug]
    # only works with g++
    cmake.cxxflags.append = -D_GLIBCXX_DEBUG

    [libc++-debug]
    # only works with clang++
    cmake.cxxflags.append = -D_LIBCPP_DEBUG=1

Using the above flags, I've been able to turn on iterator debugging for
entire projects without modifying any CMake code.  This also makes it easier
to enable these features on third-party libraries you're incorporating in
your projects.


.. _Cmake: https://cmake.org
.. _find_package: https://cmake.org/cmake/help/v3.8/command/find_package.html
.. _profiles: Profiles
