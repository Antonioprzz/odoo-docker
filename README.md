# 🏢 Odoo 18 con Docker

Entorno de desarrollo del ERP **Odoo 18** con **Docker Compose** y **PostgreSQL 15**, preparado para la asignatura de **Sistemas de Gestión Empresarial** de DAM.

## Qué incluye

| Servicio | Imagen | Función |
|---|---|---|
| `db` | `postgres:15` | Base de datos de Odoo |
| `odoo` | `odoo:18` | Servidor de Odoo, accesible en el puerto 8069 |

- Red propia (`odoo_network`) para que los contenedores se comuniquen.
- Volúmenes persistentes (`db_data` y `odoo_data`): los datos no se pierden al parar los contenedores.
- Configuración externa en `config/` y carpeta `addons/` para desarrollar módulos propios.

## Estructura

```
odoo-docker/
├── docker-compose.yml
├── config/
│   └── odoo.conf.example   # plantilla de configuración
└── addons/                 # módulos propios
```

## Puesta en marcha

1. Crea la configuración a partir de la plantilla y cambia `admin_passwd`:
   ```bash
   cp config/odoo.conf.example config/odoo.conf
   ```
2. Levanta los contenedores:
   ```bash
   docker compose up -d
   ```
3. Abre <http://localhost:8069> y crea la base de datos.

Para pararlo: `docker compose down` (los datos se conservan en los volúmenes).

> Las contraseñas de este repositorio son las de ejemplo para desarrollo local. No uses esta configuración en producción.

## Tecnologías

Odoo 18, Docker, Docker Compose, PostgreSQL
