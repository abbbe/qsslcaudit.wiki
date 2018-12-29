This page documents the development workflow of QSSLCAUDIT.

* Master branch contains only tested production-ready code, along with up-to-date binary packages.
* Development of new features and bugfixes is done in separate branches, stemmed from master.
* When a feature or a bugfix is ready, developer creates a pull request. Rebase to master before push is mandatory.
* Each commit to each branch gets built from sources and tested. Developer is informed about the outcome.
* Each pull request towards master gets built, packaged, and tested from packages. Pull request marked accordingly.