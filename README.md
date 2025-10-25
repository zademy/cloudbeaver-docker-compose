# CloudBeaver Docker Setup with Oracle Database

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://www.docker.com/)
[![CloudBeaver](https://img.shields.io/badge/CloudBeaver-Latest-blue)](https://dbeaver.com/cloudbeaver/)
[![Oracle](https://img.shields.io/badge/Oracle-23ai-F80000?logo=oracle)](https://www.oracle.com/database/)
[![GitHub](https://img.shields.io/badge/GitHub-zademy%2Fcloudbeaver--docker--compose-181717?logo=github)](https://github.com/zademy/cloudbeaver-docker-compose)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/zademy/cloudbeaver-docker-compose/pulls)
[![Community](https://img.shields.io/badge/Community-Driven-orange.svg)](https://github.com/zademy/cloudbeaver-docker-compose/discussions)

A free, community-driven Docker Compose setup for CloudBeaver with Oracle Database 23ai - a complete web-based database management environment that includes CloudBeaver for managing multiple databases and a pre-configured Oracle Database 23ai instance for development and testing.

> **Open Source Community Project** - This is a libre (free) project for the community. Contributions are welcome!

## 🌟 Features

- **CloudBeaver** - Latest version with web-based database management interface
- **Oracle Database 23ai** - Pre-configured Oracle Database with development schema
- **Watchtower** - Automatic container updates and image management
- **Security Hardened** - Brute force protection, session management, and secure defaults
- **Persistent Storage** - Docker-managed volumes for workspace, configuration, and database data
- **Health Monitoring** - Built-in health checks for all services
- **Logging** - Configured with size-limited JSON logs (5MB max, 2 files)
- **Network Isolation** - Dedicated bridge network for service communication
- **Development Ready** - Pre-configured development user with sample data and schemas

## 📋 Prerequisites

- Docker Engine 20.10 or higher
- Docker Compose V2
- Minimum 4GB RAM (Oracle Database requires more resources)
- Ports 8978 and 1521 available
- Oracle account for accessing Oracle Database images (free registration required)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/zademy/cloudbeaver-docker-compose.git
cd cloudbeaver-docker-compose
```

### 2. Start the Services

```bash
docker compose up -d
```

### 3. Access CloudBeaver

Open your browser and navigate to:
```
http://localhost:8978
```

### 4. Initial Setup

On first access, you'll be prompted to:
- Create an admin account
- Configure authentication settings
- Set up your first database connection

### 5. Connect to Oracle Database (Pre-configured)

The setup includes a pre-configured Oracle Database 23ai with a development user:

**Oracle Connection Details:**
- **Host**: `localhost` (or `host.docker.internal` from CloudBeaver container)
- **Port**: `1521`
- **Service Name**: `FREEPDB1`
- **Username**: `devuser`
- **Password**: `DevPassword123`

**Sample Schema Available:**
- Tables: DEPARTMENTS, EMPLOYEES, PROJECTS, EMPLOYEE_PROJECTS
- Views: V_EMPLOYEE_DETAILS, V_PROJECT_ASSIGNMENTS
- Procedures: ADD_EMPLOYEE, GET_EMPLOYEE_COUNT
- Sample data included for testing

## 🔧 Configuration

### Environment Variables

#### CloudBeaver Service

| Variable | Default | Description |
|----------|---------|-------------|
| `CLOUDBEAVER_SERVICE_PORT` | 8978 | Web interface port |
| `CLOUDBEAVER_BRUTE_FORCE_PROTECTION_ENABLED` | true | Enable brute force protection |
| `CLOUDBEAVER_MAX_FAILED_LOGINS` | 10 | Maximum failed login attempts |
| `CLOUDBEAVER_BLOCK_PERIOD` | 300 | Block period in seconds |
| `CLOUDBEAVER_EXPIRE_SESSION_AFTER_PERIOD` | 1800000 | Session timeout in milliseconds |
| `CLOUDBEAVER_APP_ANONYMOUS_ACCESS_ENABLED` | false | Disable for production |
| `CLOUDBEAVER_APP_SUPPORTS_CUSTOM_CONNECTIONS` | true | Allow custom connections |

#### Oracle Database Service

| Variable | Default | Description |
|----------|---------|-------------|
| `ORACLE_PWD` | OraclePassword123 | Database password for SYS, SYSTEM and PDBADMIN users |
| `ORACLE_CHARACTERSET` | AL32UTF8 | Database character set |
| `ENABLE_ARCHIVELOG` | true | Enable archive log mode |
| `ENABLE_FORCE_LOGGING` | true | Enable force logging mode |

#### Watchtower Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `WATCHTOWER_POLL_INTERVAL` | 86400 | Update check interval in seconds (24 hours) |
| `WATCHTOWER_SCOPE` | cloudbeaver | Container monitoring scope |
| `WATCHTOWER_CLEANUP` | true | Remove old images after update |
| `WATCHTOWER_INCLUDE_STOPPED` | true | Monitor stopped containers |
| `WATCHTOWER_INCLUDE_RESTARTING` | true | Monitor restarting containers |
| `WATCHTOWER_DEBUG` | false | Enable debug logging |
| `WATCHTOWER_RUN_ONCE` | false | Run once and exit |

### Volumes

- `cloudbeaver-workspace` - User workspaces and saved queries
- `cloudbeaver-conf` - Configuration files and connection settings
- `cloudbeaver-oracle-data` - Oracle Database data files

### Port Mappings

| Host Port | Container Port | Service |
|-----------|----------------|---------|
| 8978 | 8978 | CloudBeaver web interface |
| 1521 | 1521 | Oracle Database listener |

## 🔐 Database Connections

### Oracle Database (Pre-configured)

The Oracle Database is already set up and ready to use:

1. Navigate to **Connections** → **New Connection**
2. Select **Oracle**
3. Fill in the following:
   - **Host**: `host.docker.internal`
   - **Port**: `1521`
   - **Database**: `FREEPDB1`
   - **Username**: `devuser`
   - **Password**: `DevPassword123`
   - **Driver**: Oracle Thin

### PostgreSQL Connection

⚠️ **Important**: When connecting to PostgreSQL databases, you **must** provide a password. PostgreSQL uses SCRAM-based authentication which requires credentials.

1. Navigate to **Connections** → **New Connection**
2. Select **PostgreSQL**
3. Fill in the following:
   - **Host**: `your-postgres-host`
   - **Port**: `5432`
   - **Database**: `your-database`
   - **Username**: `your-username`
   - **Password**: `your-password` ⚠️ **Required**
   - **Authentication**: Database Native

### Other Databases

CloudBeaver supports many other databases including:
- MySQL/MariaDB
- SQL Server
- MongoDB
- SQLite
- And many more...

See [CloudBeaver Documentation](https://dbeaver.com/docs/cloudbeaver/) for complete list.

## 📊 Service Management

### View Logs

```bash
# CloudBeaver logs
docker compose logs cloudbeaver -f

# Oracle Database logs
docker compose logs oracle-db -f

# Watchtower logs
docker compose logs watchtower -f

# All services
docker compose logs -f
```

### Restart Services

```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart cloudbeaver
docker compose restart oracle-db
```

### Stop Services

```bash
docker compose down
```

### Stop and Remove Volumes

```bash
docker compose down -v
```

⚠️ **Warning**: This will delete all workspace data, configurations, and Oracle Database data!

### Oracle Database Management

```bash
# Connect to Oracle Database as SYSDBA
docker exec -it cloudbeaver-oracle sqlplus / as sysdba

# Connect as development user
docker exec -it cloudbeaver-oracle sqlplus devuser/DevPassword123@FREEPDB1

# Check Oracle Database status
docker exec -it cloudbeaver-oracle sqlplus / as sysdba @/opt/oracle/scripts/startup/01_startup_checks.sql
```

## 🔒 Security Considerations

### Production Deployment

For production environments:

1. **Disable Anonymous Access** (already configured)
   ```yaml
   - CLOUDBEAVER_APP_ANONYMOUS_ACCESS_ENABLED=false
   ```

2. **Strong Passwords** - Enforce strong admin passwords

3. **Regular Backups** - Backup volumes regularly:
   ```bash
   docker run --rm -v cloudbeaver-workspace:/data -v $(pwd):/backup alpine tar czf /backup/cloudbeaver-backup.tar.gz /data
   ```

4. **Update Regularly** - Watchtower handles this automatically

### Network Security

All services run in an isolated bridge network. Only port 8978 is exposed to the host.

## 🛠️ Troubleshooting

### CloudBeaver Won't Start

Check logs:
```bash
docker compose logs cloudbeaver
```

Verify port availability:
```bash
netstat -an | findstr "8978"  # Windows
ss -tulpn | grep 8978         # Linux
```

### Oracle Database Won't Start

Oracle Database requires more time to initialize (up to 5 minutes):

```bash
# Check Oracle logs
docker compose logs oracle-db -f

# Check container status
docker compose ps

# Wait for full initialization
docker compose logs oracle-db | grep "DATABASE IS READY TO USE"
```

### Connection Issues

1. **Oracle Connection Issues**:
   - Ensure Oracle Database is fully initialized (wait for "DATABASE IS READY TO USE" message)
   - Verify service name: `FREEPDB1`
   - Check credentials: `devuser` / `DevPassword123`
   - Use `host.docker.internal` as host from CloudBeaver

2. **Other Database Issues**:
   - Ensure the database server is accessible
   - Verify credentials are correct
   - Check firewall rules
   - Confirm password is provided (required for PostgreSQL SCRAM auth)

### Health Check Failing

Wait for the startup periods:
- CloudBeaver: 40 seconds
- Oracle Database: 120 seconds

Then check:
```bash
docker compose ps
```

### Reset to Factory Settings

```bash
docker compose down -v
docker compose up -d
```

⚠️ **Warning**: This will delete all data including Oracle Database schemas and data.

### Oracle Database Specific Issues

**Listener Issues**:
```bash
# Check listener status
docker exec cloudbeaver-oracle lsnrctl status

# Restart listener
docker exec cloudbeaver-oracle lsnrctl reload
```

**Database Connection Issues**:
```bash
# Test connection from container
docker exec cloudbeaver-oracle sqlplus / as sysdba @/opt/oracle/scripts/startup/01_startup_checks.sql
```

## 📚 Documentation

- [Architecture Overview](ARCHITECTURE.adoc)
- [Oracle Database Setup Guide](ORACLE_SETUP.md)
- [Scripts Documentation](scripts/README.md)
- [Contributing Guidelines](CONTRIBUTING.adoc)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)

## 🤝 Contributing

Contributions are welcome! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting PRs.

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- [CloudBeaver Official Documentation](https://dbeaver.com/docs/cloudbeaver/)
- [DBeaver GitHub Repository](https://github.com/dbeaver/cloudbeaver)
- [Docker Hub - CloudBeaver](https://hub.docker.com/r/dbeaver/cloudbeaver)
- [Watchtower Documentation](https://containrrr.dev/watchtower/)

## 💬 Support

- **Issues**: Report bugs via [GitHub Issues](https://github.com/zademy/cloudbeaver-docker-compose/issues)
- **Discussions**: Join [GitHub Discussions](https://github.com/zademy/cloudbeaver-docker-compose/discussions)
- **CloudBeaver Community**: [DBeaver Forum](https://github.com/dbeaver/dbeaver/discussions)

## ⚡ Performance Tips

1. **Resource Limits**: Add resource constraints in production:
   ```yaml
   deploy:
     resources:
       limits:
         cpus: '2'
         memory: 2G
   ```

2. **Volume Drivers**: For production, consider using named volumes with specific drivers

3. **Monitoring**: Integrate with Prometheus/Grafana for monitoring

## 🗺️ Roadmap

- [x] Add Oracle Database 23ai service
- [ ] HTTPS/TLS configuration guide
- [ ] Backup automation scripts
- [ ] Monitoring integration examples (Prometheus/Grafana)
- [ ] Multi-database connection templates
- [ ] Kubernetes deployment manifests
- [ ] Oracle Database security hardening guide
- [ ] Performance tuning guide

---

**Note**: This is a **free, community-maintained** Docker Compose configuration. It's libre (free as in freedom) and open for everyone to use, modify, and contribute to. For official CloudBeaver support, please visit the [DBeaver website](https://dbeaver.com/).

## 🌟 About This Project

This project is maintained by the community at [zademy/cloudbeaver-docker-compose](https://github.com/zademy/cloudbeaver-docker-compose). We believe in:

- **Free and Open Source Software (FOSS)** - Released under Apache License 2.0
- **Community Collaboration** - Your contributions make this better for everyone
- **Simplicity** - Easy setup and deployment for all skill levels
- **Best Practices** - Following Docker and security standards
- **Complete Development Environment** - Not just CloudBeaver, but a full database development stack

### Why This Project?

Setting up a complete database development environment can be challenging. This project provides:

- ✅ Ready-to-use Docker Compose configuration
- ✅ CloudBeaver with Oracle Database 23ai pre-configured
- ✅ Automatic updates via Watchtower
- ✅ Persistent storage with Docker volumes
- ✅ Production-ready logging configuration
- ✅ Comprehensive documentation
- ✅ Development-ready Oracle Database with sample schemas
- ✅ Security-hardened configuration

### Community First

This is **not** a commercial project. It's built **by the community, for the community**. We welcome:

- 🐛 Bug reports
- 💡 Feature suggestions
- 📖 Documentation improvements
- 🔧 Code contributions
- ⭐ Stars and shares to help others discover this project

### Special Thanks

- **DBeaver Team** - For creating the excellent CloudBeaver product
- **Oracle** - For providing Oracle Database 23ai Free container image
- **Docker Community** - For the containerization platform that makes this possible
