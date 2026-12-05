# TallerBD-2026-Medina-Luis — Control de Préstamos de Equipo Tecnológico

Aplicación web transaccional para administrar el inventario individual, las entregas y las devoluciones de equipo tecnológico en el Departamento de Soporte y Servicios Tecnológicos.

* **Desarrollador:** Luis Carlo Medina Saucedo
* **Asignatura:** Taller de Base de Datos (2026)
* **Institución:** Tecnológico Nacional de México
* **Base de datos asignada:** `db_inventario-21`

---

## Puesta en Marcha en Servidor (Debian 13 + Apache + MariaDB)

### 1. Requisitos del entorno
* Debian GNU/Linux 13 con **Apache 2**, **PHP 8.4** (extensión `pdo_mysql` habilitada) y **MariaDB 11.8.6**.

### 2. Preparación de la base de datos
Conéctate al gestor (`sudo mariadb`) y ejecuta:

```sql
CREATE DATABASE IF NOT EXISTS `db_inventario-21`
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'usrdb-21'@'%' IDENTIFIED BY 'm14pp';
GRANT ALL PRIVILEGES ON `db_inventario-21`.* TO 'usrdb-21'@'%';
FLUSH PRIVILEGES;
```
### 3. Importación de tablas y datos semilla
Desde la carpeta raíz del proyecto, carga el archivo Script.sql

### 4. Publicación y cuentas de acceso
Copia el directorio del proyecto en la ruta servida por Apache (/var/www/app-inventario), verifica las credenciales en config/conexion.php e inicia sesión en login.php con cualquiera de las cuentas precargadas:admin / password y invitado / secret

### 5. Estructura del Repositorio

```text

    luismedinasaucedo-tallerbd-2026-medina-luis/
    ├── README.md
    ├── index.php
    ├── Script.sql
    ├── config/
    │   ├── auth.php
    │   └── conexion.php
    ├── css/
    │   └── estilos.css
    ├── js/
    │   └── app.js
    └── pages/
        ├── catalogos.php
        ├── equipos.php
        ├── inicio.php
        ├── login.php
        ├── logout.php
        ├── prestamos.php
        └── solicitantes.php

```
### 6. Diagrama Entidad-Relación


```text
+-------------------+         +--------------------+         +-------------------+
|   DEPARTAMENTOS   |         |    SOLICITANTES    |         |     USUARIOS      |
+-------------------+         +--------------------+         +-------------------+
| PK id_departamento|1       N| PK id_solicitante  |         | PK id_usuario     |
| UK nombre         |--------<| UK numero_control  |         | UK num_empleado   |
+-------------------+         |    nombre_completo |         |    nombre_completo|
                              | FK id_departamento |         | UK username       |
                              +--------------------+         |    password_hash  |
                                        | 1                  |    rol            |
                                        |                    |    activo         |
                                        |                    +-------------------+
                                        | N                        | 1       | 1
                                        v                          |         |
+-------------------+         +--------------------+               |         |
|    CATEGORIAS     |         |     PRESTAMOS      |<--------------+         |
+-------------------+         +--------------------+ (id_usuario_entrega)    |
| PK id_categoria   |1       N| PK id_prestamo     |<------------------------+
| UK nombre         |---+     | FK id_equipo       | (id_usuario_recibe)
|    descripcion    |   |     | FK id_solicitante  |
+-------------------+   |     | FK id_usuario_entr.|
                        |     | FK id_usuario_rec. |
                        |     |    fecha_prestamo  |
                        |     |    fecha_prevista  |
                        |     |    fecha_devol_real|
                        |     |    estado_prestamo |
                        |     |    condicion_devol |
                        |     |    req_mantenim.   |
                        |     +--------------------+
                        |               ^ N
                        v               | 1
                      +--------------------+
                      |      EQUIPOS       |
                      +--------------------+
                      | PK id_equipo       |
                      | UK codigo_invent.  |
                      | UK numero_serie    |
                      |    descripcion     |
                      |    marca           |
                      |    modelo          |
                      | FK id_categoria    |
                      |    estado          |
                      |    condicion_fisica|
                      +--------------------+

```