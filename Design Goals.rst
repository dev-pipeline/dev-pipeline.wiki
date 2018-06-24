dev-pipeline is influenced by the Unix philosophy, and thus comforms to
design goals that keep that philosophy in mind.


Upstream Packages Don't Change
------------------------------
If a developer chooses to use dev-pipeline to manage their projects, they
shouldn't have to modify existing repositories to achieve this.  In
general, each component that's managed as a distinct repository should be
able to integrate with dev-pipeline even if the maintainers of that
repository don't know dev-pipeline exists.  By avoiding modifying
existing projects, it allows different users the freedom to use different
tools.

What is acceptable is modifying a repository to use methods that permit
external consumption (e.g., a CMake_ project should install targets using
export functionality).  Changes like this are good candidates to
incorporate in a project anyway, and are useful regardless of whether
dev-pipeline is used.


dev-pipelien is Tool Agnostic
-----------------------------
Internal design should not assume a specific type of project (e.g., git
and CMake).  Code to support tools should be as isolated as possible.


Guardrails Should be Minimized
------------------------------
"Unix was not designed to stop you from doing stupid things, because that
would also stop you from doing clever things." - Doug Gwyn

When possible (keeping in mind tool-agnosticism), dev-pipeline should
warn about poor behavior and usage, but it should not obstruct a user.
Users should be free to experiment with patterns and usage, even if for
no purpose besides exploring ideas.


.. _CMake: https://cmake.org
