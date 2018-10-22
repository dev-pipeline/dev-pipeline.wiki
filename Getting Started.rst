This tutorial will assume :code:`git` as a source control tool and
CMake_ as a build tool for each component.  You're free to use any
supported source control and build tools (including none at all).

If you don't already have :code:`git` and :code:`cmake` installed, do so
now.


Installing
----------
The easiest way to install dev-pipeline is using pip_; if you don't
already have it installed, pip should be available through the package
manager on any Linux distribution.

.. code:: bash

    $ pip3 install dev-pipeline


Installing for Developers
~~~~~~~~~~~~~~~~~~~~~~~~~
If you want to go bleeding edge, or if you're a dev-pipeline developer,
you can install directly from the repository checkout.

.. code:: bash

    $ git clone https://github.com/dev-pipeline/dev-pipeline.git
    $ cd dev-pipeline
    $ pip3 install --user -e .

Note that this method is less reliable than installing using the
previous command; the live repo is under active development, so it's
easy for bugs to slip in.  In addition, code is being migrated to
plugins and expected functionality may not be available.


build.config
------------
The heart of every project is the configuration: :code:`build.config`.
This file will contain all the information about evertyhing that you'll
build in a project, including dependencies on other packages.  Start by
creating an empty directory and creating a new :code:`git` project.

.. code:: bash

    $ mkdir dev-pipeline-tutorial
    $ cd dev-pipeline-tutorial
    $ git init .

Open up your favorite text editor so we can write :code:`build.config`.
For now we'll use the fmt_ library, so start with these contents:

.. code:: ini

    [fmtlib]
    scm.tool = git
    build.tool = cmake
    git.uri = https://github.com/fmtlib/fmt
    git.revision = 5.0.0

It should be pretty human-readable; the component should be checked out
using :code:`git` and built using :code:`cmake`.  It doesn't need any
special CMake settings, but :code:`git` needs to know the uri and the
revision to check out.  For this example, we'll grab the most recent tag
that showed up on Github.

That's actually enough to test out.


Building
--------
Before we can build anything, we need to configure a buil directory.

.. code:: bash

    $ dev-pipeline configure

If you don't get any error messages, the command worked.  You should
have a build directory (:code:`build` by default) that's ready to use.
Once a build directory is configured, you can use it without having to
run :code:`dev-pipeilne configure` again; it'll automatically
reconfigure your project if the corresponding :code:`build.config`
changes (along with a few other triggers, but don't worry about those
right now).  Enter your new directory and :code:`bootstrap` your
project.

.. code:: bash

    build $ dev-pipeline bootstrap
    Cloning into '/home/stephen/dev-pipeline-demo/fmtlib'...
    remote: Counting objects: 13683, done.
    remote: Compressing objects: 100% (28/28), done.
    remote: Total 13683 (delta 33), reused 49 (delta 25), pack-reused 13620
    Receiving objects: 100% (13683/13683), 6.29 MiB | 7.30 MiB/s, done.
    Resolving deltas: 100% (9401/9401), done.
    Note: checking out '5.0.0'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by performing another checkout.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -b with the checkout command again. Example:

    git checkout -b <new-branch-name>

    HEAD is now at 5386f1d Update version
    -- CMake version: 3.9.6
    -- The C compiler identification is GNU 7.3.0
    -- The CXX compiler identification is GNU 7.3.0
    -- Check for working C compiler: /usr/bin/cc
    # ...
    [ 95%] Built target header-only-test
    [100%] Built target noexception-test
    Install the project...
    -- Install configuration: "Release"
    -- Installing: install/usr/local/lib64/cmake/fmt/fmt-config.cmake
    -- Installing: install/usr/local/lib64/cmake/fmt/fmt-config-version.cmake
    -- Installing: install/usr/local/lib64/cmake/fmt/fmt-targets.cmake
    -- Installing: install/usr/local/lib64/cmake/fmt/fmt-targets-release.cmake
    -- Installing: install/usr/local/lib64/libfmt.a
    -- Installing: install/usr/local/include/fmt/core.h
    -- Installing: install/usr/local/include/fmt/format.h
    -- Installing: install/usr/local/include/fmt/format-inl.h
    -- Installing: install/usr/local/include/fmt/ostream.h
    -- Installing: install/usr/local/include/fmt/printf.h
    -- Installing: install/usr/local/include/fmt/time.h
    -- Installing: install/usr/local/include/fmt/ranges.h
    -- Installing: install/usr/local/include/fmt/posix.h

If it's not obvious, :code:`dev-pipeline bootstrap` will clone (or
update, if the working copy exists), build it, and install it.  If you
check the contents of your build directory, you'll see a folder called
:code:`fmtlib` that looks exactly like a regular CMake build folder;
yuou can even go in that folder and use :code:`make` manually if you
want.

If it all went well, commit :code:`build.config` to the repository you
created earlier; this way you can track changes to build configuration
over time.  You may also want to create a :code:`.gitignore` file so
your build directories and source checkouts don't show up when you run
:code:`git status`.


Adding a Dependant Component
----------------------------
If we just wanted to build fmt_ then htis was an elaborate way to do it,
so let's use it for something.  Open your :code:`build.config` and adde
the following:

.. code:: ini

    [fmtdemo]
    scm.tool = git
    build.tool = cmake
    git.uri = https://github.com/snewell/fmtdemo
    build.no_install =
    depends =
        fmtlib
    cmake.args = -Dfmt_DIR=${fmtlib:dp.build_dir}/install/usr/local/lib64/cmake/fmt

Most of this looks similar, but there are a few new bits.

* :code:`build.no_install` just tells dev-pipeline this component doesn't
  install anything.
* :code:`depends` is a comma-separated list of components
  :code:`fmtdemo` depends on, whether during the checkout or build
  steps.
* :code:`cmake.args` is a comma-separted list of extra arguments to pass
  when invoking :code:`cmake`.  Here we're telling it where to find
  :code:`fmt`, since we want to use the version we're building (think
  about cross-compiling, where a system-wide install wouldn't be
  appropraite).

You probably know the next step: go into your build folder and run :code:`dev-pipeline bootstrap`.  You'll notice two things:

1. :code:`fmtlib` is built again; this is because dev-pipeline sees it's
   a dependency of :code:`fmtdemo` and verifies that it's up to date.
   Since we already build :code:`fmtlib` though, the operation is fast.
2. :code:`fmtdmo` is checked out and built.


.. code:: bash

    Cloning into '/home/stephen/dev-pipeline-demo/fmtdemo'...
    remote: Counting objects: 4, done.
    remote: Compressing objects: 100% (4/4), done.
    remote: Total 4 (delta 0), reused 4 (delta 0), pack-reused 0
    Unpacking objects: 100% (4/4), done.
    -- The CXX compiler identification is GNU 7.3.0
    -- Check for working CXX compiler: /usr/x86_64-pc-linux-gnu/gcc-bin/7.3.0/c++
    -- Check for working CXX compiler: /usr/x86_64-pc-linux-gnu/gcc-bin/7.3.0/c++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- Configuring done
    -- Generating done
    -- Build files have been written to: /home/stephen/dev-pipeline-demo/build/fmtdemo
    Scanning dependencies of target fmtdemo
    [ 50%] Building CXX object CMakeFiles/fmtdemo.dir/fmtdemo.cpp.o
    [100%] Linking CXX executable fmtdemo
    [100%] Built target fmtdemo

Like with :code:`fmtlib`, there's a build folder for :code:`fmtdemo` you
can explore.  If you build verbosely in that folder
(:code:`make clean; make VERBOSE=1`) you'll see it's using the
:code:`fmtlib` that was built earlier.

If everything worked, commit the changes to :code:`build.config` (don't
forget to update your :code:`.gitignore`).


Improving build.config
----------------------
Let's do some housekeeping to make things a bit more manageable going
forward.  First of all, both components in thsi project use
:code:`git` and :code:`cmake`, so listing them multiple times is noise.
You can use a :code:`[DEFAULT]` section to set variables that everything
else will inherit from.  If a component needs non-default settings, they
can of course be overriden.

.. code:: ini

    [DEFAULT]
    build.tool = cmake
    scm.tool = git

Now, the :code:`camke.args` entry for :code:`fmtdemo` is ugly, and if
multiple things need tg use :code:`fmtlib` we're going to end up wtih
copy/pasted configuration.  In addition, your system might have installed
to a different path.  Let's fix both of these problems.


.. code:: ini

    [fmtlib]
    # ...
    build.artifact_paths =
        cmake_path=fmt-targets.cmake
    dep_args =
        -Dfmt_DIR=${dp.build.artifact_path.cmake_path}

This tells dev-pipeline to find the file :code:`fmt-targets.cmake` and
store its location in the key :code:`dp.build.artifact_path.cmake_path`;
that helps solve the portability issue.  Next, we'll use that key to put
:code:`fmtlib`'s dependent arguments with the actual package.  The final
:code:`build.config` should look something like this:

.. code:: ini

    [DEFAULT]
    build.tool = cmake
    scm.tool = git

    [fmtlib]
    git.uri = https://github.com/fmtlib/fmt
    git.revision = 5.0.0
    build.artifact_paths =
        cmake_path=fmt-targets.cmake
    dep_args =
        -Dfmt_DIR=${dp.build.artifact_path.cmake_path}

    [fmtdemo]
    git.uri = https://github.com/snewell/fmtdemo
    build.no_install =
    depends =
        fmtlib
    cmake.args =
        ${fmtlib:dep_args}

Feel free to build again if you want to test out the changes.


Going Forward
-------------
This should be enough to get started.  Add additional components to your
:code:`build.config`, and as long as you ensure :code:`depends` and
:code:`cmake.args` are set correctly, everything will always build with
dependency order guaranteed.  Your component repositories shouldn't need
any modifiations, provide they're designed to be consumed or to consume
things from a configuration-determined location (CMake meets this
requirements, provided the component's developers used it properly).

If you want to control more fine-grained aspects of your builds (e.g., compilation flags or build type), have a look at Profiles_.


.. _fmt: https://github.com/fmtlib/fmt/
.. _CMake: https://cmake.org
.. _pip: https://pip.pypa.io/
.. _Profiles: Profiles
