This page documents the development workflow of QSSLCAUDIT.

Our deliverables:
* Source code in GitHub repo, with up-to-date instructions how to build the tool.
* Master branch contains tested production-ready code, along with up-to-date binary packages.
* DEB packages for Debian and Ubuntu, available for download from GitHub releases/ directory.
* RPM packages for ALT Linux, available for download from GitHub releases/ directory.
* Docker container, pushed into Docker Hub.
* Ubuntu PPA XXX TBC what/how.
* Dockerfiles for test/development environments for all supported platforms, available from repo.

Workflow:
* Development of new features and bugfixes is done in separate branches, stemmed from master.
* When a feature or a bugfix is ready, developer creates a pull request. Rebase to master before push is mandatory.
* Each commit to each branch gets built from sources and tested. Developer is informed about the outcome.
* Each pull request towards master gets built, packaged, and tested from packages. If build/test fails pull is blocked.