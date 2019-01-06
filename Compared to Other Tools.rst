Package Managers
----------------
dev-pipeline doesn't attempt to be a traditional package manager like
Conan_ or Pip_, but it can fill some of the same needs.  This page seeks
to clarify the roles each type of tool would play.

* Package managers are often tightly integrated with a project, to the
  point where projects are designed to work with a specific package
  manager.  For example, many Python projects (including dev-pipeline)
  contain a :code:`setup.py` file designed to be consumed by Pip_. For
  CMake-based projects using Hunter_, package management is integrated
  directly with the project's :code:`CMakeLists.txt` files.

  On the other hand, dev-pipeline configurations lives in a repository
  independent of project components; the individual component repositories
  never need to know about dev-pipeline.
* Most package managers are focused on a specific language; C++ package
  managers are usually aware of compiler and operating system compatibility.
  This makes them excellent for those languages.

  dev-pipeline is designed to be language, operating system, and project
  agnostic.  Despite first used for C++ projects on Linux, only minimal
  changes (support for environment modification) were required to support
  LaTeX projects.


Sub-repositories
----------------
Sub-repositories (or sub-modules to use git's terminology) work fine when
used *only* at the top-level of a project; beyond that, sub-repositories
don't scale over time.

* Most source control tools only support certain types of source control
  when using sub-repositories.

  dev-pipeline permits mixing and matching of repository formats, so long
  as the appropriate plugin exists.  In addition, dev-pipeline's
  :code:`build.config` permits controlling where components are checked
  out, meaning the sub-repository structure can be mimiced using dev-pipeline.
* Using sub-repositories requires understanding the build systems of all
  components.  Even if all repositories within an organization build using
  the same method, third-party software may use different build tools and
  processes.

  dev-pipleline permits mixing and matching of build systems.  Because
  components are passed the appropriate arguments to find dependent
  packages, using identical build systems is far less important.  In
  addition, because builds types are provided using plugins, supporting
  new build types is a one-time cost and available for all dev-pipeline
  projects.
* If a project's sub-repositories follow the diamond pattern, sub-repositories
  have numerous issues.  The diamond pattern occurs when:

    * The top-level project has two sub-repositories: A and B
    * A and B's repositories each have sub-repositories, including one on
      a common library C.

  In this scenario, you run into the following issues:

    * Multiple copies of C are checked out.  At minimum, this is a waste
      of disk and bandwidth.
    * Depending no the build system in use, it might be impossible to build
      without modifying the upstream code.  This can happens if the build
      systems detect the same targets (provided by C) multiple times.
    * If it's important that the same version of C is used by everything
      (e.g., binary compatibility issues), it requires keeping multiple
      repositories in sync; this could require changing upstream projects.

  Assuming component repositories don't contain sub-repositories,
  dev-pipeline has none of the above issues.  Because dev-pipeline
  components list all dependencies explicitly, there's only one copy of
  C that's checked out and built; the same copy will be available to
  components A and B.


Google's repo_ Tool
-------------------
* repo is designed just around source control; dev-pipeline has other
  features as well.
* repo has a much richer command set, including checking whether the
  repositories it manages are in the expected state.  dev-pipeline has a
  much simpler feature set, especially in regards to source control.
* repo only supports git; dev-pipeline only installs git functionality
  by default, and other tooling is available through additional plugins.


.. _Conan: https://conan.io/
.. _Hunter: https://github.com/ruslo/hunter
.. _Pip: https://pypi.org/project/pip/
.. _repo: https://source.android.com/setup/develop
