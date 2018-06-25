The ideal :code:`build.config` has only the information required to build
a project, and details like compilers and build flags are omitted.  Even
though it may be useful to provide all this information directly in a
:code:`build.config`, it leads to several problems.

* The same :code:`build.config` can't be used by users unless they have
  compatible build environments.  This means embedded flags for a
  specific compiler (e.g., :code:`gcc`) means you can't use a compiler
  that doesn't accept those flags (e.g., Visual C++).
* It leads to copy and pasting.  If you have multiple projects, there's a
  good chance the debug flags are the same across all of them.
* Different users and targets may have different preferences.  Somebody
  building gneral purpose code may use :code:`-O2` for their optimization
  flags, but if that same software is being built for an embedded system,
  flags like :code:`-march` are useful.
* Cross-compiling is hard.  Developers may have toolchaisn installed in
  different locations, making it difficult to coordinate configuration in
  the same file.  If the software has to be built for multiple platforms,
  things can get even more complex.
* It's harder to migrate to new toolchains.  If a team is considering
  adopting a newer compiler, the ideal scenario would be to let the
  experimenting team members use existing configurations working out the
  kinks as necessary; this is difficult if they have to modify the same
  :code:`build.config` that the regular developers depend on, and even
  with source control it can get messy.

Instead, that information should be provided via profiles, since profiles
are local to a user and system by design.


profiles.conf
-------------
To solve some of the above problems, dev-pipeline will read settings from
:code:`~/.dev-pipeline/profiles.conf` while running
:code:`dev-pipeline configure`.  This file looks similar to the
:code:`build.config` format, but each section represents addtional
configuration to apply across a project.

Here's a small example:

.. code:: ini

    [clang]
    cmake.cc.override = clang
    cmake.cxx.override = clang++

    [libc++]
    # only works with clang++
    cmake.cxxflags.append = -stdlib=libc++

    [rpi]
    cmake.toolchain_file.override = /home/stephen/cmake_toolchains/rpi.cmake


Now a developer using these profiles can use :code:`clang` or pass a
cross-compilation toolchain to CMake_ when each component in a project is
configured.  Using the same :code:`build.config`, a project could be
built using the default compiler, :code:`clang`, and whatever toolchain
is specified in :code:`rpi.cmake`.


Best Practices
--------------
Use the Appropritae Modifier
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Note the use of :code:`override` in the above example; this ensures the
profile can override settings from :code:`build.config`.  Use the
aproopriate modifier (e.g., :code:`append`, :code:`prepend`) based on
what's being set.


Leverage your Tools
~~~~~~~~~~~~~~~~~~~
The example above modifies CMake settings, but largely gets out of the
way.  Instead of trying to set the Raspberry Pi compiler directly, it's
simpler to leverage a toolchain file.  Supporting multiple target
platforms becomes as simple as adding a profile with the correct
toolahin set.


Think Aggregation
~~~~~~~~~~~~~~~~~
Most profiles should be short and only modify a few things.  A build
folder can be associated with multiple profiles, so if they can be
composed you have more options down the road.  For example, it makes
sense to have different profiles for debug and release builds, although
they may reference flags from another profile.

.. code:: ini

    [flags]
    cmake.cflags.append = -pipe -Wall -Wextra -Wshadow -Wundef -pedantic
    cmake.cflags.debug.append = -ggdb3 -O0
    cmake.cflags.minsizerel.append = -Os
    cmake.cflags.release.append = -O2
    cmake.cflags.relwithdebinfo.append = -O2 -ggdb3
    cmake.cxxflags.append = ${cmake.cflags.append}
    cmake.cxxflags.debug.append = ${cmake.cflags.debug.append}
    cmake.cxxflags.minsizerel.append = ${cmake.cflags.minsizerel.append}
    cmake.cxxflags.release.append = ${cmake.cflags.release.append}
    cmake.cxxflags.relwithdebinfo.append = ${cmake.cflags.relwithdebinfo.append}

    [debug]
    cmake.build_type.override = Debug

    [release]
    cmake.build_type.override = Release


.. _Cmake: https://cmake.org
