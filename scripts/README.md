# Scripts de Inicialización y Startup - Oracle Database

Esta carpeta contiene scripts personalizados que se ejecutan automáticamente en diferentes momentos del ciclo de vida de la base de datos Oracle 23ai incluida en este proyecto CloudBeaver Docker Setup.

## 📁 Estructura

```
scripts/
├── setup/      # Scripts ejecutados UNA VEZ después de crear la base de datos
└── startup/    # Scripts ejecutados CADA VEZ que inicia el contenedor
```

## 🎯 Propósito

Estos scripts están diseñados para:

- **Automatizar la configuración** de Oracle Database para desarrollo
- **Crear un entorno de desarrollo listo para usar** con datos de ejemplo
- **Configurar el listener** para conexiones remotas automáticamente
- **Proporcionar verificaciones de salud** al inicio del contenedor
- **Facilitar el desarrollo** con un schema pre-configurado

## 🔧 Scripts de Setup

Los scripts en la carpeta [`setup/`](setup/) se ejecutan **una sola vez** después de que la base de datos se crea por primera vez.

### Scripts Incluidos

#### [01_create_tablespaces.sql](setup/01_create_tablespaces.sql)
Crea tablespaces personalizados para la aplicación:
- `APP_DATA` - Para datos de la aplicación
- `APP_INDEXES` - Para índices

#### [02_create_dev_user.sql](setup/02_create_dev_user.sql) ⭐ PRINCIPAL
Crea un usuario de desarrollo completo con:

**Credenciales:**
- **Usuario:** `devuser`
- **Password:** `DevPassword123`
- **Tablespace por defecto:** `USERS`

**Permisos:**
- Acceso COMPLETO para desarrollo (CREATE, ALTER, DROP, SELECT, INSERT, UPDATE, DELETE)
- Permisos administrativos para desarrollo (SELECT ANY TABLE, EXECUTE ANY PROCEDURE, etc.)
- Cuota ilimitada en tablespaces

**Schema de prueba pre-configurado:**
- **Tablas:** DEPARTMENTS, EMPLOYEES, PROJECTS, EMPLOYEE_PROJECTS
- **Vistas:** V_EMPLOYEE_DETAILS, V_PROJECT_ASSIGNMENTS
- **Procedimientos:** ADD_EMPLOYEE, GET_EMPLOYEE_COUNT
- **Triggers:** Actualización automática de timestamps
- **Índices:** Optimización de rendimiento para consultas comunes
- **Secuencias:** SEQ_CUSTOM_ID para generación de IDs personalizados
- **Datos de ejemplo:** 4 departamentos, 4 empleados, 3 proyectos con asignaciones

**✅ Perfecto para:** Desarrollo, testing, demos, aprendizaje
**⚠️ No usar en producción:** Tiene permisos muy amplios

**Conexión desde CloudBeaver:**
- **Host:** `host.docker.internal`
- **Port:** `1521`
- **Service Name:** `FREEPDB1`
- **Username:** `devuser`
- **Password:** `DevPassword123`

### Uso

Los scripts se ejecutan en orden alfabético. Para agregar tus propios scripts:

1. Crea un archivo `.sql` o `.sh` en la carpeta `setup/`
2. Usa nombres con prefijo numérico para controlar el orden (ej: `03_mi_script.sql`)
3. El script se ejecutará automáticamente la próxima vez que se cree la base de datos

**Ejemplo:**

```sql
-- scripts/setup/03_create_my_schema.sql
ALTER SESSION SET CONTAINER = FREEPDB1;

CREATE TABLE devuser.my_table (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100)
);
```

---

## 🚀 Scripts de Startup

Los scripts en la carpeta [`startup/`](startup/) se ejecutan **cada vez** que el contenedor inicia.

### Scripts Incluidos

#### [00_configure_listener.sh](startup/00_configure_listener.sh) ⭐ IMPORTANTE
Configura el Oracle Listener para aceptar conexiones remotas:

**Configuración del Listener:**
- Inicia el listener si no está corriendo
- Configura `listener.ora` para escuchar en 0.0.0.0:1521
- Configura `tnsnames.ora` para FREE y FREEPDB1
- Establece timeout de conexión de 120 segundos
- Habilita conexiones desde fuera del contenedor
- Recarga el listener con la nueva configuración

**Servicios configurados:**
- **FREE:** Base de datos contenedora (CDB)
- **FREEPDB1:** Base de datos pluggable (PDB) para desarrollo

**⚠️ Sin este script, no podrás conectarte desde fuera del contenedor**

**Verificación del listener:**
```bash
# Verificar estado del listener
docker exec cloudbeaver-oracle lsnrctl status

# Verificar servicios disponibles
docker exec cloudbeaver-oracle lsnrctl services
```

#### [01_startup_checks.sql](startup/01_startup_checks.sql)
Realiza verificaciones de salud al iniciar:

**Verificaciones de la base de datos:**
- Información general de la base de datos (nombre, modo de apertura, modo de log)
- Estado de la instancia (nombre, host, versión, estado, hora de inicio)
- Estado de los PDBs (nombre, modo de apertura, estado restringido)
- Uso de tablespaces (espacio utilizado y máximo por tablespace)

**Propósito:**
- Diagnosticar problemas de inicio
- Verificar que la base de datos esté lista para conexiones
- Proporcionar información útil para troubleshooting
- Monitorear el uso de recursos

**Resultados esperados:**
- Base de datos en modo READ WRITE
- Instancia STATUS = ACTIVE
- PDBs en modo READ WRITE y no restringidas
- Uso de tablespaces visible para monitoreo

### Uso

Ideal para:
- Verificaciones de salud
- Inicialización de tablas temporales
- Limpieza de datos antiguos
- Configuración de parámetros de sesión

**Ejemplo:**

```sql
-- scripts/startup/02_cleanup_temp_data.sql
ALTER SESSION SET CONTAINER = FREEPDB1;

-- Limpiar datos temporales más antiguos que 7 días
DELETE FROM devuser.temp_logs 
WHERE created_date < SYSDATE - 7;

COMMIT;
```

---

## 📝 Tipos de Scripts Soportados

### Scripts SQL (`.sql`)
```sql
-- Conectarse al PDB
ALTER SESSION SET CONTAINER = FREEPDB1;

-- Tu código SQL aquí
CREATE TABLE...
INSERT INTO...
```

### Scripts Shell (`.sh`)
```bash
#!/bin/bash
# Tu código shell aquí
sqlplus / as sysdba << EOF
  -- Comandos SQL
  SELECT * FROM dual;
EOF
```

⚠️ **Importante:** Los scripts shell deben tener permisos de ejecución

---

## 🔄 Activar los Scripts en Docker Compose

Los scripts ya están configurados en `docker-compose.yml`. Las líneas relevantes son:

```yaml
volumes:
  - cloudbeaver-oracle-data:/opt/oracle/oradata
  
  # Scripts de configuración (ya incluidos)
  - ./scripts/setup:/opt/oracle/scripts/setup
  - ./scripts/startup:/opt/oracle/scripts/startup
```

**Nota:** Estos volúmenes ya están configurados en el `docker-compose.yml` del proyecto, por lo que los scripts se ejecutarán automáticamente.

**Orden de ejecución:**
1. **Setup scripts:** Se ejecutan una vez cuando la base de datos se crea por primera vez
2. **Startup scripts:** Se ejecutan cada vez que el contenedor se inicia

---

## 💡 Mejores Prácticas

### 1. **Nomenclatura y Orden**
- Usa prefijos numéricos para controlar el orden de ejecución
- `01_first.sql`, `02_second.sql`, etc.
- Los scripts se ejecutan en orden alfabético

### 2. **Idempotencia (Setup Scripts)**
Los scripts de setup deben ser idempotentes (pueden ejecutarse múltiples veces sin errores):

```sql
-- Mal (fallará si la tabla ya existe)
CREATE TABLE my_table (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100)
);

-- Bien (maneja existencia)
BEGIN
    EXECUTE IMMEDIATE 'CREATE TABLE my_table (
        id NUMBER PRIMARY KEY,
        name VARCHAR2(100)
    )';
EXCEPTION
    WHEN OTHERS THEN
        IF SQLCODE = -955 THEN
            DBMS_OUTPUT.PUT_LINE('Tabla my_table ya existe');
        ELSE
            RAISE;
        END IF;
END;
/
```

### 3. **Manejo de Errores**
Incluye manejo de errores apropiado:

```sql
-- Configurar manejo de errores
WHENEVER SQLERROR EXIT SQL.SQLCODE
WHENEVER OSERROR EXIT FAILURE

-- Capturar y registrar errores
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
        DBMS_OUTPUT.PUT_LINE('SQLCODE: ' || SQLCODE);
        RAISE;
```

### 4. **Logging y Debugging**
Incluye mensajes informativos:

```sql
SET SERVEROUTPUT ON SIZE UNLIMITED
BEGIN
    DBMS_OUTPUT.PUT_LINE('==========================================');
    DBMS_OUTPUT.PUT_LINE('Ejecutando script: 01_create_tablespaces.sql');
    DBMS_OUTPUT.PUT_LINE('Timestamp: ' || TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS'));
    DBMS_OUTPUT.PUT_LINE('==========================================');
END;
/
```

### 5. **Contexto de Contenedor**
Siempre especifica el PDB si es necesario:

```sql
-- Conectarse al PDB de desarrollo
ALTER SESSION SET CONTAINER = FREEPDB1;

-- Verificar contexto actual
SELECT SYS_CONTEXT('USERENV', 'CON_NAME') AS current_container FROM DUAL;
```

### 6. **Performance Considerations**
- Usa `AUTOCOMMIT OFF` para transacciones controladas
- Implementa `COMMIT` explícito después de operaciones grandes
- Considera usar `NOLOGGING` para operaciones masivas de carga
- Recopila estadísticas después de crear objetos grandes

```sql
-- Recopilar estadísticas después de crear tablas grandes
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS('DEVUSER', 'EMPLOYEES');
END;
/
```

---

## 🧪 Probar tus Scripts

Antes de agregar scripts al contenedor, pruébalos manualmente:

```powershell
# Copiar script al contenedor
docker cp mi_script.sql oracle-26ai-free:/tmp/

# Ejecutar manualmente
docker exec -it oracle-26ai-free sqlplus / as sysdba @/tmp/mi_script.sql
```

---

## 📚 Ejemplos Adicionales

### Script de Setup: Crear Secuencias

```sql
-- scripts/setup/04_create_sequences.sql
ALTER SESSION SET CONTAINER = FREEPDB1;

CREATE SEQUENCE devuser.user_id_seq
    START WITH 1
    INCREMENT BY 1
    NOCACHE
    NOCYCLE;

CREATE SEQUENCE devuser.order_id_seq
    START WITH 1000
    INCREMENT BY 1
    NOCACHE
    NOCYCLE;
```

### Script de Startup: Verificar Conectividad

```sql
-- scripts/startup/02_verify_connectivity.sql
SET SERVEROUTPUT ON

BEGIN
    DBMS_OUTPUT.PUT_LINE('=================================');
    DBMS_OUTPUT.PUT_LINE('Database Startup Verification');
    DBMS_OUTPUT.PUT_LINE('=================================');
    DBMS_OUTPUT.PUT_LINE('Timestamp: ' || TO_CHAR(SYSDATE, 'YYYY-MM-DD HH24:MI:SS'));
    DBMS_OUTPUT.PUT_LINE('User: ' || USER);
    DBMS_OUTPUT.PUT_LINE('Database: ' || SYS_CONTEXT('USERENV', 'DB_NAME'));
    DBMS_OUTPUT.PUT_LINE('=================================');
END;
/
```

---

## 🔙 Volver

- [README Principal](../README.md)
- [Documentación de Oracle](../ORACLE_SETUP.md)
- [Documentación de Arquitectura](../ARCHITECTURE.adoc)

---

## 🔗 Referencias

### Documentación Oficial de Oracle
- [Oracle Database 23ai Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/23/)
- [Oracle Database SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/)
- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/)
- [Oracle Database Administrator's Guide](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/)

### Recursos de la Comunidad
- [Oracle Community Forums](https://community.oracle.com/)
- [Stack Overflow Oracle Tag](https://stackoverflow.com/questions/tagged/oracle)
- [Oracle Blog](https://blogs.oracle.com/)

### Herramientas Útiles
- [Oracle SQL Developer](https://www.oracle.com/tools/sql-developer/)
- [Oracle Data Pump](https://docs.oracle.com/en/database/oracle/oracle-database/23/sutil/)
- [Oracle Recovery Manager (RMAN)](https://docs.oracle.com/en/database/oracle/oracle-database/23/bradv/)
