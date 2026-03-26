# MySQL + phpMyAdmin con Docker Compose

Entorno local reproducible: **MySQL 8** y **phpMyAdmin** con Docker Compose. Pensado para desarrollo, práctica y pruebas en **Windows, macOS y Linux**.

## Tabla de contenidos

- [Objetivo](#objetivo)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Configuración (.env)](#configuración-env)
- [Servicios](#servicios)
- [Cómo levantar el proyecto](#cómo-levantar-el-proyecto)
- [Acceso (MySQL y phpMyAdmin)](#acceso-mysql-y-phpmyadmin)
- [Comandos útiles](#comandos-útiles)
- [Solución de problemas](#solución-de-problemas)
- [Licencia y autor](#licencia-y-autor)

## Objetivo

- Levantar MySQL sin instalarlo directamente en el sistema operativo.
- Administrar la base desde el navegador con phpMyAdmin.
- Persistir datos entre reinicios mediante **volúmenes nombrados** de Docker.
- Disponer de una base inicial (`mysql` por defecto) con credenciales de solo **desarrollo local**.

## Estructura del proyecto

```text
MySQL/
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

Tras el primer `docker compose up -d`, Docker crea volúmenes (suelen llevar prefijo del nombre del proyecto), por ejemplo:

- `<proyecto>_mysql_data` — datos de MySQL
- `<proyecto>_phpmyadmin_data` — sesiones de phpMyAdmin

## Configuración (.env)

Puedes crear un `.env` en la raíz para ajustar puertos, versiones y credenciales **sin editar** `docker-compose.yml`. Si no existe `.env`, Compose usa los valores por defecto definidos en el compose.

**Crear `.env` desde la plantilla**

```bash
cp .env.example .env
```

En Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

**Ejemplo de variables** (ajusta contraseña y, si quieres, el nombre de la base):

```env
MYSQL_VERSION=8.0
PHPMYADMIN_VERSION=latest
MYSQL_PORT=3306
PHPMYADMIN_PORT=8081
MYSQL_ROOT_PASSWORD=tu_password_root
MYSQL_DATABASE=nombre_de_tu_base
```

Por defecto la base indicada en `MYSQL_DATABASE` es **`mysql`** (coincide con la base del sistema de MySQL; si prefieres una base solo para tus tablas, pon otro nombre, por ejemplo `mi_app`).

Solo se define el usuario **`root`** en MySQL (no se crea usuario de aplicación en el compose). En phpMyAdmin inicia sesión con **`root`** y la contraseña de `MYSQL_ROOT_PASSWORD`.

## Servicios

| Servicio     | Rol | Detalle breve |
|-------------|-----|----------------|
| `myDB`      | MySQL | Imagen `mysql:${MYSQL_VERSION}` (por defecto `8.0`), puerto host `${MYSQL_PORT}` → `3306`, volumen `mysql_data`, `healthcheck`. |
| `phpMyAdmin` | UI web | Imagen `phpmyadmin:${PHPMYADMIN_VERSION}`, puerto `${PHPMYADMIN_PORT}` → `80`, `PMA_HOST=myDB`, espera a MySQL sano (`depends_on` + `service_healthy`). |

Red interna: **`course_net`** (bridge). Dentro de Docker el host de MySQL es el nombre del servicio: **`myDB`**. Desde tu PC usa **`localhost`** y el puerto configurado.

## Cómo levantar el proyecto

### 1) Requisitos

- Docker en ejecución (Docker Desktop en Windows/macOS; Docker Engine + plugin Compose en Linux).
- Docker Compose v2: `docker compose version`.

### 2) Entrar en la carpeta del proyecto

Sitúate en el directorio donde está `docker-compose.yml` (ajusta la ruta a tu máquina).

**Linux / macOS** (Bash, zsh, terminal del sistema):

```bash
cd /ruta/a/tu/proyecto/MySQL
```

**Windows** (PowerShell):

```powershell
cd "C:\ruta\a\tu\proyecto\MySQL"
```

**Windows** (Símbolo del sistema / CMD):

```cmd
cd /d C:\ruta\a\tu\proyecto\MySQL
```

### 3) Arrancar en segundo plano

```bash
docker compose up -d
```

### 4) Comprobar estado

```bash
docker compose ps
```

Deberías ver el servicio **`myDB`** en estado **`healthy`** y **`phpMyAdmin`** en **`Up`**.

## Acceso (MySQL y phpMyAdmin)

Los valores concretos salen de tu `.env` o, si no hay `.env`, de los defaults del `docker-compose.yml`.

**MySQL desde el host** (DBeaver, cliente, app en tu máquina)

| Campo | Valor |
|--------|--------|
| Host | `127.0.0.1` o `localhost` |
| Puerto | el de `MYSQL_PORT` (por defecto `3306`) |
| Usuario | `root` |
| Contraseña | `MYSQL_ROOT_PASSWORD` (por defecto en compose: `root`) |
| Base | `MYSQL_DATABASE` (por defecto: `mysql`) |

**phpMyAdmin**

- URL: `http://localhost:<PHPMYADMIN_PORT>` (por defecto puerto `8081`).
- Usuario: `root` y la misma contraseña que `MYSQL_ROOT_PASSWORD`.

## Comandos útiles

```bash
docker compose down
docker compose restart
docker volume ls

docker compose logs -f myDB
docker compose logs -f phpMyAdmin

docker compose exec myDB mysql -u root -p
docker compose exec myDB mysql -u root -p -e "SHOW DATABASES;"

# Borra contenedores y volúmenes de este proyecto (pierdes los datos de MySQL)
docker compose down -v
```

## Solución de problemas

- **Cliente en el host no conecta:** usa `localhost` o `127.0.0.1`, no `myDB` (ese nombre solo resuelve dentro de la red de Docker).
- **phpMyAdmin no carga:** `docker compose ps` y `docker compose logs phpMyAdmin`.
- **MySQL aún no listo:** el compose espera a `healthy`; espera unos segundos y recarga phpMyAdmin.
- **Puerto 3306 u 8081 ocupado:** cambia `MYSQL_PORT` y `PHPMYADMIN_PORT` en `.env` o libera el puerto en el sistema.

## Licencia y autor

Uso educativo y desarrollo local.

**Autor:** Yamil G. Zaracho R.
