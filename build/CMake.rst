CMake_ is a cross-platform build-system generator primarily designed for
C and C++ projects.  It's become the de-facto standard for C and C++
builds, especially when portability is desired.

dev-pipeline provides built-in support for CMake projects.


Best Practices
--------------
When developing a pacakge, there are some methods you can use to improve
integration with dev-pipeline.

Avoid Platform-Dependent Paths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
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

Try to stick to generic paths (e.g., the bottom three) during
installation.  Since :code:`lib` could be modified by the local system
(e.g., :code:`lib64` on 64-bit Unix systems), removing it entirely avoids
the problem.  A good standard is :code:`<prefix>/share/<name>/cmake/`


.. _Cmake: https://cmake.org
.. _find_package: https://cmake.org/cmake/help/v3.8/command/find_package.html
