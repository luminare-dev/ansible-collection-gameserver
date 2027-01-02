# Changelog

All notable changes to this project are listed here, newest first. The sections follow
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). release-please writes each entry from
the Conventional Commit titles of the merged pull requests; do not edit entries by hand.

<!-- release-please inserts each new release above the first line that starts with "## ["
     (or "## " and a digit). Keep the "Origin" entry below as the last entry of this file. -->

## [0.3.0](https://github.com/luminare-dev/ansible-collection-gameserver/compare/v0.2.2...v0.3.0) (2027-01-02)


### Added

* **fxserver:** run build 38435 by default ([#42](https://github.com/luminare-dev/ansible-collection-gameserver/issues/42)) ([9d35226](https://github.com/luminare-dev/ansible-collection-gameserver/commit/9d352261fc1d38fccbaa1ee3f8fccad09dc08349))

## [0.2.2](https://github.com/luminare-dev/ansible-collection-gameserver/compare/v0.2.1...v0.2.2) (2027-01-01)


### Fixed

* **e2e:** count leftovers correctly and show the server log on failure ([#36](https://github.com/luminare-dev/ansible-collection-gameserver/issues/36)) ([edbecb0](https://github.com/luminare-dev/ansible-collection-gameserver/commit/edbecb016be7ee697f405ab8405a9d72b8e4e2fe))
* **e2e:** read /info.json without a JSON content type ([#40](https://github.com/luminare-dev/ansible-collection-gameserver/issues/40)) ([def4a07](https://github.com/luminare-dev/ansible-collection-gameserver/commit/def4a07d2bbdae5960cbed446939d794f369bbc7))
* **fxserver:** keep the server running under systemd ([#39](https://github.com/luminare-dev/ansible-collection-gameserver/issues/39)) ([c1eaaa5](https://github.com/luminare-dev/ansible-collection-gameserver/commit/c1eaaa506b5e5b70632e960f97b6754fd2cda71d))

## [0.2.1](https://github.com/luminare-dev/ansible-collection-gameserver/compare/v0.2.0...v0.2.1) (2026-12-25)


### Fixed

* refresh the apt cache when the package lists are missing ([#29](https://github.com/luminare-dev/ansible-collection-gameserver/issues/29)) ([30d96a9](https://github.com/luminare-dev/ansible-collection-gameserver/commit/30d96a973dd920847aec91b8da4af9db268f10bb))

## [0.2.0](https://github.com/luminare-dev/ansible-collection-gameserver/compare/v0.1.0...v0.2.0) (2026-10-22)


### Added

* **gameserver_observability:** add the role that wires the observability pack ([#8](https://github.com/luminare-dev/ansible-collection-gameserver/issues/8)) ([a815c3c](https://github.com/luminare-dev/ansible-collection-gameserver/commit/a815c3c4f3e7126e1970c234b169aafb1c2b299e))

## 0.1.0 (2026-10-22)


### Added

* add the game server playbook with an example inventory and the end-to-end run ([#7](https://github.com/luminare-dev/ansible-collection-gameserver/issues/7)) ([9090717](https://github.com/luminare-dev/ansible-collection-gameserver/commit/909071700828d40e0d33e39bf6572ba413f6d9f2))
* **fxserver:** add the fxserver role with updates, rollback and backups ([#3](https://github.com/luminare-dev/ansible-collection-gameserver/issues/3)) ([4005e5c](https://github.com/luminare-dev/ansible-collection-gameserver/commit/4005e5c1d68b4740e7bd15b6c2cc701899012d70))
* **txadmin:** add the txadmin role ([#5](https://github.com/luminare-dev/ansible-collection-gameserver/issues/5)) ([0e6e360](https://github.com/luminare-dev/ansible-collection-gameserver/commit/0e6e36088745689ed02a7dfbb04b1517489883d4))

## [Origin] - created from oss-template

This repository was created from
[luminare-dev/oss-template](https://github.com/luminare-dev/oss-template). Releases are listed
above this entry.
