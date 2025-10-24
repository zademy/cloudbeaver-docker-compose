# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2025-10-23

### Added
- Initial release of CloudBeaver Docker Compose setup
- CloudBeaver service with latest image
- Watchtower for automatic container updates
- Docker-managed volumes for workspace and configuration
- Health checks for service monitoring
- Log rotation configuration (5MB max, 2 files)
- Isolated bridge network for services
- Comprehensive documentation:
  - README.md with quick start guide
  - ARCHITECTURE.adoc with detailed architecture documentation
  - CONTRIBUTING.adoc with contribution guidelines
  - CODE_OF_CONDUCT.md for community standards
  - LICENSE (Apache 2.0)
- Security features:
  - Brute force protection (max 10 failed logins)
  - Session timeout (30 minutes)
  - Anonymous access disabled by default
- Repository configuration:
  - .gitignore for common files
  - GitHub-ready documentation structure

### Documentation
- PostgreSQL SCRAM authentication requirements documented
- Connection setup instructions
- Troubleshooting guide
- Service management commands
- Backup and restore procedures

[Unreleased]: https://github.com/zademy/cloudbeaver-docker-compose/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/zademy/cloudbeaver-docker-compose/releases/tag/v1.0.0
