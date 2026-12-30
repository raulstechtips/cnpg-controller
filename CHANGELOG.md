# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- [DEVSECOPS-253](https://raulstechtips.atlassian.net/browse/DEVSECOPS-253)
  - Add the Barman Cloud plugin (chart `plugin-barman-cloud` `0.9.0`), which backs up PostgreSQL clusters to S3 and restores them. It does nothing to a database until its `Cluster` names the plugin.
  - Add the CloudNativePG operator (chart `cloudnative-pg` `0.29.2`) as a wrapper chart. It replaces the upstream chart, and the Argo CD app `cnpg-operator` gets the new name `cnpg-controller`. The operator version, its resources and their names stay the same. Operator values move below the key `cloudnative-pg`.

### Changed

- Dependency updates
  - Upgrade `jenkins-shared-library` from `1.3.0` to `2.1.1`.

- Dependency updates
  - Upgrade the `cloudnative-pg` chart from `0.29.2` to `0.30.0`.

[Unreleased]: https://github.com/raulstechtips/cnpg-controller/commits/main
