
# Oracle Database Setup and Configuration Guide

This guide provides comprehensive information for setting up, configuring, and using the Oracle Database 23ai instance included in this CloudBeaver Docker setup.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Initial Setup](#initial-setup)
- [Connection Configuration](#connection-configuration)
- [Development Schema](#development-schema)
- [Database Management](#database-management)
- [Performance Tuning](#performance-tuning)
- [Security Configuration](#security-configuration)
- [Backup and Recovery](#backup-and-recovery)
- [Troubleshooting](#troubleshooting)
- [Advanced Configuration](#advanced-configuration)

## 🌟 Overview

This Docker Compose setup includes Oracle Database 23ai Free edition with:

- **Pre-configured Development Environment**: Ready-to-use database with sample schemas
- **Development User**: `devuser` with comprehensive permissions for development
- **Sample Data**: Complete schema with tables, views, procedures, and sample data
- **Automated Scripts**: Setup and startup scripts for database initialization
- **Remote Access**: Configured listener for external connections

## 📋 Prerequisites

### System Requirements

- **RAM**: Minimum 4GB (8GB+ recommended for development)
- **Disk Space**: Minimum 10GB available
- **Docker**: Version 20.10 or higher
- **Oracle Account**: Free Oracle account for container registry access

### Oracle Account Setup

1. Visit [Oracle Container Registry](https://container-registry.oracle.com/)
2. Sign up for a free Oracle account
3. Accept license terms for Oracle Database Free
4. Log in to pull Oracle images:

```bash
docker login container-registry.oracle.com
```

## 🚀 Initial Setup

### 1. Start the Services

```bash
# Start all services
docker compose up -d

# View Oracle Database logs
docker compose logs oracle-db -f
```

### 2. Wait for Initialization

Oracle Database requires significant time to initialize (up to 5 minutes):

```bash
# Monitor initialization progress
docker compose logs oracle-db | grep "DATABASE IS READY TO USE"

# Check container status
docker compose ps
```

### 3. Verify Database Status

```bash
# Connect as SYSDBA
docker exec -it cloudbeaver-oracle sqlplus / as sysdba

# Check database status
SELECT name, open_mode FROM v$database;

# Check PDB status
SELECT name, open_mode FROM v$pdbs;
```

## 🔗 Connection Configuration

### From CloudBeaver

1. Navigate to **Connections** → **New Connection**
2. Select **Oracle**
3. Configure connection:

| Setting | Value |
|---------|-------|
| **Host** | `host.docker.internal` |
| **Port** | `1521` |
| **Database** | `FREEPDB1` |
| **Username** | `devuser` |
| **Password** | `DevPassword123` |
| **Driver** | Oracle Thin |

### From External Applications

```bash
# Using SQL*Plus
sqlplus devuser/DevPassword123@//localhost:1521/FREEPDB1

# Using JDBC URL
jdbc:oracle:thin:@localhost:1521:FREEPDB1

# Connection string format
(DESCRIPTION=
  (ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))
  (CONNECT_DATA=(SERVICE_NAME=FREEPDB1))
)
```

### From Docker Container

```bash
# Connect to Oracle container
docker exec -it cloudbeaver-oracle bash

# Connect as SYSDBA
sqlplus / as sysdba

# Connect as development user
sqlplus devuser/DevPassword123@FREEPDB1
```

## 🗄️ Development Schema

The Oracle Database includes a comprehensive development schema:

### Tables

| Table | Description | Columns |
|-------|-------------|----------|
| `DEPARTMENTS` | Company departments | DEPT_ID, DEPT_NAME, LOCATION, CREATED_DATE, UPDATED_DATE |
| `EMPLOYEES` | Employee information | EMP_ID, FIRST_NAME, LAST_NAME, EMAIL, PHONE, HIRE_DATE, SALARY, DEPT_ID |
| `PROJECTS` | Project management | PROJECT_ID, PROJECT_NAME, DESCRIPTION, START_DATE, END_DATE, STATUS, BUDGET |
| `EMPLOYEE_PROJECTS` | Many-to-many relationship | EMP_ID, PROJECT_ID, ROLE, ASSIGNED_DATE |

### Views

| View | Purpose |
|-------|---------|
| `V_EMPLOYEE_DETAILS` | Complete employee information with department details |
| `V_PROJECT_ASSIGNMENTS` | Project assignments with employee details |

### Stored Procedures

| Procedure | Purpose |
|-----------|---------|
| `ADD_EMPLOYEE` | Add new employee with validation |
| `GET_EMPLOYEE_COUNT` | Return total number of employees |

### Triggers

| Trigger | Purpose |
|---------|---------|
| `TRG_EMPLOYEES_UPDATE` | Auto-update UPDATED_DATE timestamp |
| `TRG_DEPARTMENTS_UPDATE` | Auto-update UPDATED_DATE timestamp |
| `TRG_PROJECTS_UPDATE` | Auto-update UPDATED_DATE timestamp |

### Sample Data

- **4 Departments**: Engineering, Sales, Marketing, Human Resources
- **4 Employees**: Sample employee records with various departments
- **3 Projects**: Database Migration, Mobile App Development, Cloud Migration
- **Assignments**: Employee-project relationships with roles

## 🛠️ Database Management

### User Management

```sql
-- Create new user
CREATE USER newuser IDENTIFIED BY SecurePassword123
DEFAULT TABLESPACE USERS
TEMPORARY TABLESPACE TEMP;

-- Grant basic privileges
GRANT CONNECT, RESOURCE TO newuser;
GRANT CREATE SESSION TO newuser;
GRANT UNLIMITED TABLESPACE TO newuser;

-- Grant object creation privileges
GRANT CREATE TABLE, CREATE VIEW, CREATE PROCEDURE TO newuser;
```

### Table Management

```sql
-- Create new table
CREATE TABLE newuser.sample_table (
    id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR2(100) NOT NULL,
    description CLOB,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create index
CREATE INDEX idx_sample_name ON newuser.sample_table(name);

-- Add foreign key
ALTER TABLE newuser.sample_table
ADD CONSTRAINT fk_dept_id 
FOREIGN KEY (dept_id) REFERENCES departments(dept_id);
```

### Data Management

```sql
-- Insert data
INSERT INTO newuser.sample_table (name, description)
VALUES ('Test Record', 'This is a test record');

-- Update data
UPDATE newuser.sample_table
SET description = 'Updated description'
WHERE id = 1;

-- Delete data
DELETE FROM newuser.sample_table WHERE id = 1;

-- Commit changes
COMMIT;

-- Rollback changes
ROLLBACK;
```

## ⚡ Performance Tuning

### Basic Performance Queries

```sql
-- Check table sizes
SELECT 
    table_name,
    ROUND(num_rows * avg_row_len / 1024 / 1024, 2) AS size_mb
FROM user_tables
ORDER BY size_mb DESC;

-- Check index usage
SELECT 
    index_name,
    table_name,
    uniqueness,
    status
FROM user_indexes;

-- Check session statistics
SELECT 
    sid,
    username,
    status,
    logon_time
FROM v$session
WHERE username IS NOT NULL;
```

### Optimization Tips

1. **Use appropriate data types**: Choose the smallest sufficient data type
2. **Create indexes**: On frequently queried columns
3. **Use bind variables**: Instead of literal values in SQL
4. **Analyze tables**: Regularly update statistics
5. **Monitor performance**: Use AWR reports and performance views

```sql
-- Gather table statistics
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS('DEVUSER', 'EMPLOYEES');
END;
/

-- Analyze execution plan
EXPLAIN PLAN FOR
SELECT * FROM employees WHERE dept_id = 1;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

## 🔒 Security Configuration

### User Security

```sql
-- Lock user account
ALTER USER devuser ACCOUNT LOCK;

-- Unlock user account
ALTER USER devuser ACCOUNT UNLOCK;

-- Change password
ALTER USER devuser IDENTIFIED BY NewSecurePassword123;

-- Set password expiration
ALTER USER devuser PASSWORD EXPIRE;
```

### Privilege Management

```sql
-- Revoke excessive privileges
REVOKE UNLIMITED TABLESPACE FROM devuser;

-- Grant specific quotas
ALTER USER devuser QUOTA 100M ON USERS;
ALTER USER devuser QUOTA 50M ON APP_DATA;

-- Grant role-based privileges
CREATE ROLE app_developer;
GRANT CREATE TABLE, CREATE VIEW, CREATE PROCEDURE TO app_developer;
GRANT app_developer TO devuser;
```

### Audit Configuration

```sql
-- Enable auditing
AUDIT INSERT, UPDATE, DELETE ON devuser.employees;
AUDIT SELECT TABLE BY devuser;

-- View audit trail
SELECT * FROM dba_audit_trail
WHERE owner = 'DEVUSER'
ORDER BY timestamp DESC;
```

## 💾 Backup and Recovery

### Export Data

```bash
# Full database export
docker exec cloudbeaver-oracle expdp system/$ORACLE_PWD@FREEPDB1 \
FULL=Y \
DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=full_backup_$(date +%Y%m%d).dmp \
LOGFILE=full_backup_$(date +%Y%m%d).log

# Schema export
docker exec cloudbeaver-oracle expdp devuser/DevPassword123@FREEPDB1 \
SCHEMAS=DEVUSER \
DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=devuser_backup_$(date +%Y%m%d).dmp \
LOGFILE=devuser_backup_$(date +%Y%m%d).log
```

### Import Data

```bash
# Full database import
docker exec cloudbeaver-oracle impdp system/$ORACLE_PWD@FREEPDB1 \
FULL=Y \
DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=full_backup_20231025.dmp \
LOGFILE=import_full_$(date +%Y%m%d).log

# Schema import
docker exec cloudbeaver-oracle impdp devuser/DevPassword123@FREEPDB1 \
SCHEMAS=DEVUSER \
DIRECTORY=DATA_PUMP_DIR \
DUMPFILE=devuser_backup_20231025.dmp \
LOGFILE=import_devuser_$(date +%Y%m%d).log
```

### Recovery Procedures

```sql
-- Point-in-time recovery (requires flashback)
FLASHBACK TABLE devuser.employees TO TIMESTAMP 
TO_TIMESTAMP('2023-10-25 10:00:00', 'YYYY-MM-DD HH24:MI:SS');

-- Recover dropped table
FLASHBACK TABLE devuser.dropped_table TO BEFORE DROP;

-- Check flashback status
SELECT * FROM flashbacks
-- Check flashback status
SELECT * FROM v$flashback_database_log;

-- Check recoverable files
SELECT * FROM dba_flashback_time_scopes;
```

## 🔧 Advanced Configuration

### Tablespaces Management

```sql
-- Create new tablespace
CREATE TABLESPACE app_data
DATAFILE '/opt/oracle/oradata/FREEPDB1/app_data01.dbf'
SIZE 100M
AUTOEXTEND ON
NEXT 10M
MAXSIZE UNLIMITED
EXTENT MANAGEMENT LOCAL
SEGMENT SPACE MANAGEMENT AUTO;

-- Add datafile to existing tablespace
ALTER TABLESPACE app_data
ADD DATAFILE '/opt/oracle/oradata/FREEPDB1/app_data02.dbf'
SIZE 50M;

-- Monitor tablespace usage
SELECT 
    tablespace_name,
    ROUND(bytes/1024/1024, 2) AS size_mb,
    ROUND(maxbytes/1024/1024, 2) AS max_size_mb,
    ROUND((bytes/maxbytes)*100, 2) AS usage_percent
FROM dba_data_files
GROUP BY tablespace_name;
```

### Network Configuration

```sql
-- Check listener configuration
SHOW PARAMETER listener_networks;

-- Configure service registration
ALTER SYSTEM SET service_names = 'FREEPDB1,cloudbeaver' SCOPE=BOTH;

-- Check registered services
SELECT name, network_name FROM dba_services;
```

### Memory Configuration

```sql
-- Check memory settings
SHOW PARAMETER memory_target;
SHOW PARAMETER sga_target;
SHOW PARAMETER pga_aggregate_target;

-- Adjust memory settings (requires restart)
ALTER SYSTEM SET memory_target = 2G SCOPE=SPFILE;
ALTER SYSTEM SET sga_target = 1.5G SCOPE=SPFILE;
ALTER SYSTEM SET pga_aggregate_target = 512M SCOPE=SPFILE;
```

## 🐛 Troubleshooting

### Common Issues

#### Database Won't Start

**Symptoms**: Container keeps restarting
**Solutions**:
```bash
# Check logs
docker compose logs oracle-db

# Check available memory
free -h

# Check disk space
df -h

# Increase shared memory (Linux)
sudo sysctl -w kernel.shmmax=1073741824
sudo sysctl -w kernel.shmall=262144
```

#### Connection Issues

**Symptoms**: ORA-12541, ORA-12170, ORA-01034
**Solutions**:
```bash
# Check listener status
docker exec cloudbeaver-oracle lsnrctl status

# Restart listener
docker exec cloudbeaver-oracle lsnrctl reload

# Check database status
docker exec cloudbeaver-oracle sqlplus / as sysdba << EOF
SELECT status FROM v$instance;
SELECT open_mode FROM v$database;
EOF
```

#### Performance Issues

**Symptoms**: Slow queries, high CPU usage
**Solutions**:
```sql
-- Check active sessions
SELECT sid, username, status, sql_id
FROM v$session
WHERE status = 'ACTIVE';

-- Check long-running queries
SELECT sql_id, elapsed_time, executions
FROM v$sql
WHERE elapsed_time > 1000000;

-- Check wait events
SELECT event, total_waits, time_waited
FROM v$system_event
ORDER BY time_waited DESC;
```

#### Space Issues

**Symptoms**: ORA-01653, ORA-01536
**Solutions**:
```sql
-- Check tablespace usage
SELECT tablespace_name, ROUND(bytes/1024/1024, 2) AS size_mb
FROM dba_data_files;

-- Add space to tablespace
ALTER TABLESPACE USERS
ADD DATAFILE '/opt/oracle/oradata/FREEPDB1/users02.dbf'
SIZE 100M;

-- Check user quotas
SELECT username, tablespace_name, bytes, max_bytes
FROM dba_ts_quotas;
```

### Diagnostic Commands

```bash
# Container diagnostics
docker exec cloudbeaver-oracle bash -c "
echo '=== Container Info ==='
uname -a
echo ''
echo '=== Memory Info ==='
free -h
echo ''
echo '=== Disk Info ==='
df -h
echo ''
echo '=== Process Info ==='
ps aux | grep -E '(oracle|tnslsnr)'
"

# Oracle diagnostics
docker exec cloudbeaver-oracle sqlplus / as sysdba << EOF
SET PAGESIZE 50
SET LINESIZE 120

-- Database version
SELECT * FROM v$version;

-- Instance status
SELECT instance_name, status, startup_time FROM v$instance;

-- Database status
SELECT name, open_mode, log_mode FROM v$database;

-- PDB status
SELECT name, open_mode, restricted FROM v$pdbs;

-- Alert log errors
SELECT message, timestamp
FROM v\$diag_alert_ext
WHERE message LIKE '%ORA-%'
ORDER BY timestamp DESC
FETCH FIRST 10 ROWS ONLY;
EOF
```

## 📚 Additional Resources

### Oracle Documentation

- [Oracle Database 23ai Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/23/)
- [Oracle SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
- [Oracle Database Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)

### Tools and Utilities

- [Oracle SQL Developer](https://www.oracle.com/tools/sql-developer/)
- [Oracle Data Pump](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/)
- [Oracle Recovery Manager (RMAN)](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
- [Oracle Automatic Workload Repository (AWR)](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)

### Community Resources

- [Oracle Community Forums](https://community.oracle.com/)
- [Stack Overflow Oracle Tag](https://stackoverflow.com/questions/tagged/oracle)
- [Oracle Blog](https://blogs.oracle.com/)
- [Oracle YouTube Channel](https://www.youtube.com/c/oracle)

---

## 📞 Support

For issues specific to this Docker setup:

1. Check [GitHub Issues](https://github.com/zademy/cloudbeaver-docker-compose/issues)
2. Search existing issues before creating new ones
3. Include detailed logs and error messages
4. Specify your environment (OS, Docker version, etc.)

For Oracle Database specific issues:

1. Consult Oracle Documentation
2. Check Oracle Community Forums
3. Contact Oracle Support (if you have a support contract)

---

*Last Updated: 2025-10-25*