# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.0] - 2025-10-25

### Added
- **Oracle Database 23ai** - Complete Oracle Database instance with Free edition
- **Pre-configured Development Environment** - Oracle Database with development user and sample schemas
- **Enhanced Script System** - Automated setup and startup scripts for Oracle Database
- **Oracle Listener Configuration** - Automatic remote connection setup
- **Development Schema** - Complete sample database with:
  - Tables: DEPARTMENTS, EMPLOYEES, PROJECTS, EMPLOYEE_PROJECTS
  - Views: V_EMPLOYEE_DETAILS, V_PROJECT_ASSIGNMENTS
  - Procedures: ADD_EMPLOYEE, GET_EMPLOYEE_COUNT
  - Triggers: Automatic timestamp updates
  - Sample data for testing and development
- **Enhanced Documentation** - Updated all documentation to reflect new architecture
- **Oracle-Specific Health Checks** - Custom health monitoring for Oracle Database
- **Shared Memory Configuration** - Oracle Database optimized with 1GB shared memory
- **Port 1521 Exposure** - Oracle Database listener accessible from host
- **Oracle Volume Management** - Dedicated volume for Oracle Database data persistence

### Changed
- **Resource Requirements** - Increased minimum RAM requirement to 4GB for Oracle Database
- **Architecture Documentation** - Complete rewrite to include Oracle Database components
- **Network Configuration** - Updated to include Oracle Database in bridge network
- **Backup Procedures** - Enhanced with Oracle Database backup strategies
- **Troubleshooting Guide** - Added Oracle Database specific troubleshooting
- **Service Management** - Added Oracle Database management commands

### Security
- **Oracle Security Configuration** - Pre-configured with development user (devuser/DevPassword123)
- **Database Privileges** - Development user with appropriate privileges for development
- **Connection Security** - Oracle Database configured for secure remote connections

### Documentation
- **Oracle Connection Guide** - Step-by-step instructions for connecting to Oracle Database
- **Development Environment Setup** - Complete guide for using the pre-configured Oracle schema
- **Enhanced README** - Updated with Oracle Database information and connection details
- **Architecture Diagrams** - Updated to include Oracle Database in system architecture
- **Script Documentation** - Comprehensive documentation for setup and startup scripts

### Fixed
- **Oracle Initialization** - Proper handling of Oracle Database startup sequence
- **Health Check Timing** - Adjusted Oracle Database health check to 120 seconds startup period
- **Connection Issues** - Resolved Oracle Database connection configuration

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

[Unreleased]: https://github.com/zademy/cloudbeaver-docker-compose/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/zademy/cloudbeaver-docker-compose/releases/tag/v2.0.0
[1.0.0]: https://github.com/zademy/cloudbeaver-docker-compose/releases/tag/v1.0.0
