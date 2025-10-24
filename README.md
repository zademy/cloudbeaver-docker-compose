# CloudBeaver Docker Setup

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://www.docker.com/)
[![CloudBeaver](https://img.shields.io/badge/CloudBeaver-Latest-blue)](https://dbeaver.com/cloudbeaver/)
[![GitHub](https://img.shields.io/badge/GitHub-zademy%2Fcloudbeaver--docker--compose-181717?logo=github)](https://github.com/zademy/cloudbeaver-docker-compose)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/zademy/cloudbeaver-docker-compose/pulls)
[![Community](https://img.shields.io/badge/Community-Driven-orange.svg)](https://github.com/zademy/cloudbeaver-docker-compose/discussions)

A free, community-driven Docker Compose setup for CloudBeaver - a web-based database management tool that supports PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, and many other databases.

> **Open Source Community Project** - This is a libre (free) project for the community. Contributions are welcome!

## 🌟 Features

- **CloudBeaver** - Latest version with web-based database management interface
- **Watchtower** - Automatic container updates and image management
- **Security Hardened** - Brute force protection, session management, and secure defaults
- **Persistent Storage** - Docker-managed volumes for workspace and configuration
- **Health Monitoring** - Built-in health checks for service availability
- **Logging** - Configured with size-limited JSON logs (5MB max, 2 files)
- **Network Isolation** - Dedicated bridge network for service communication

## 📋 Prerequisites

- Docker Engine 20.10 or higher
- Docker Compose V2
- Minimum 2GB RAM
- Port 8978 available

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

## 🔧 Configuration

### Environment Variables

The CloudBeaver service supports the following environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `CLOUDBEAVER_SERVICE_PORT` | 8978 | Web interface port |
| `CLOUDBEAVER_BRUTE_FORCE_PROTECTION_ENABLED` | true | Enable brute force protection |
| `CLOUDBEAVER_MAX_FAILED_LOGINS` | 10 | Maximum failed login attempts |
| `CLOUDBEAVER_BLOCK_PERIOD` | 300 | Block period in seconds |
| `CLOUDBEAVER_EXPIRE_SESSION_AFTER_PERIOD` | 1800000 | Session timeout in milliseconds |
| `CLOUDBEAVER_APP_ANONYMOUS_ACCESS_ENABLED` | false | Disable for production |
| `CLOUDBEAVER_APP_SUPPORTS_CUSTOM_CONNECTIONS` | true | Allow custom connections |

### Volumes

- `cloudbeaver-workspace` - User workspaces and saved queries
- `cloudbeaver-conf` - Configuration files and connection settings

### Watchtower Configuration

Automatic updates are configured with:
- Check interval: Every 24 hours
- Automatic cleanup of old images
- Scope limited to CloudBeaver containers

## 🔐 Connecting to PostgreSQL

⚠️ **Important**: When connecting to PostgreSQL databases, you **must** provide a password. PostgreSQL uses SCRAM-based authentication which requires credentials.

### Connection Example

1. Navigate to **Connections** → **New Connection**
2. Select **PostgreSQL**
3. Fill in the following:
   - **Host**: `your-postgres-host`
   - **Port**: `5432`
   - **Database**: `your-database`
   - **Username**: `your-username`
   - **Password**: `your-password` ⚠️ **Required**
   - **Authentication**: Database Native

### Adding PostgreSQL to Docker Compose (Optional)

If you need a PostgreSQL database for testing, see [ARCHITECTURE.adoc](ARCHITECTURE.adoc) for instructions on adding PostgreSQL to this setup.

## 📊 Service Management

### View Logs

```bash
# CloudBeaver logs
docker compose logs cloudbeaver -f

# Watchtower logs
docker compose logs watchtower -f
```

### Restart Services

```bash
docker compose restart
```

### Stop Services

```bash
docker compose down
```

### Stop and Remove Volumes

```bash
docker compose down -v
```

⚠️ **Warning**: This will delete all workspace data and configurations!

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
```

### Connection Issues

1. Ensure the database server is accessible
2. Verify credentials are correct
3. Check firewall rules
4. Confirm password is provided (required for PostgreSQL SCRAM auth)

### Health Check Failing

Wait for the startup period (40 seconds), then check:
```bash
docker compose ps
```

### Reset to Factory Settings

```bash
docker compose down -v
docker compose up -d
```

## 📚 Documentation

- [Architecture Overview](ARCHITECTURE.adoc)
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

- [ ] Add PostgreSQL service example
- [ ] HTTPS/TLS configuration guide
- [ ] Backup automation scripts
- [ ] Monitoring integration examples
- [ ] Multi-database connection templates

---

**Note**: This is a **free, community-maintained** Docker Compose configuration. It's libre (free as in freedom) and open for everyone to use, modify, and contribute to. For official CloudBeaver support, please visit the [DBeaver website](https://dbeaver.com/).

## 🌟 About This Project

This project is maintained by the community at [zademy/cloudbeaver-docker-compose](https://github.com/zademy/cloudbeaver-docker-compose). We believe in:

- **Free and Open Source Software (FOSS)** - Released under Apache License 2.0
- **Community Collaboration** - Your contributions make this better for everyone
- **Simplicity** - Easy setup and deployment for all skill levels
- **Best Practices** - Following Docker and security standards

### Why This Project?

CloudBeaver is an excellent database management tool, but setting it up with Docker can be challenging. This project provides:

- ✅ Ready-to-use Docker Compose configuration
- ✅ Automatic updates via Watchtower
- ✅ Persistent storage with Docker volumes
- ✅ Production-ready logging configuration
- ✅ Comprehensive documentation

### Community First

This is **not** a commercial project. It's built **by the community, for the community**. We welcome:

- 🐛 Bug reports
- 💡 Feature suggestions
- 📖 Documentation improvements
- 🔧 Code contributions
- ⭐ Stars and shares to help others discover this project
