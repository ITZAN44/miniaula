# MiniAula

Plataforma web de cursos cortos: los instructores crean cursos con lecciones y cuestionarios, y los estudiantes avanzan lección por lección.

Proyecto final de Ingeniería Web 2.

## Tecnologías

- **API:** Node.js, Express, Sequelize, MySQL
- **Web:** React con Vite
- **Despliegue:** Docker Compose

## Cómo levantar el proyecto

Solo se necesita Docker.

```bash
cp .env.example .env
docker compose up --build
```

- Web: http://localhost:8080
- API: http://localhost:3001/api
- Documentación de la API (Swagger): http://localhost:3001/api/docs

La primera vez tarda un poco más porque MySQL crea la base. La API espera a que la base esté lista y aplica las migraciones sola al arrancar.

## Variables de entorno

Se definen en `.env` (copiado de `.env.example`). Docker Compose las lee y se las pasa a cada servicio.

| Variable | Para qué sirve |
|---|---|
| `MYSQL_DATABASE` | Nombre de la base de datos |
| `MYSQL_USER` | Usuario de MySQL que usa la API |
| `MYSQL_PASSWORD` | Contraseña de ese usuario |
| `MYSQL_ROOT_PASSWORD` | Contraseña de root de MySQL |
| `JWT_SECRET` | Clave para firmar los tokens. La API no arranca sin ella |
| `JWT_EXPIRES_IN` | Cuánto dura un token, por ejemplo `8h` |
| `API_PORT` | Puerto de la máquina donde se expone la API |
| `WEB_PORT` | Puerto de la máquina donde se expone la web. También define el origen permitido por CORS |
| `VITE_API_URL` | URL de la API que usa el frontend. Se fija al construir la imagen, así que si se cambia hay que volver a correr `docker compose up --build` |

## Cómo cargar datos de prueba (Seed)

Con los contenedores en ejecución, ejecuta en tu terminal:

```bash
docker compose exec api npm run seed
```

> **Nota:** Si ejecutas el seed más de una vez dará error por claves duplicadas. Para reiniciar los datos, ejecuta primero `seed:undo`:
> ```bash
> docker compose exec api npm run seed:undo
> docker compose exec api npm run seed
> ```

### Usuarios de prueba cargados en el Seed

Todos los usuarios tienen la contraseña: `password123`

| Rol | Nombre | Email |
|---|---|---|
| Instructor | Ana Pérez | `ana.perez@miniaula.com` |
| Instructor | Luis Rojas | `luis.rojas@miniaula.com` |
| Estudiante | Juan Pérez | `juan.perez@miniaula.com` |
| Estudiante | María Gómez | `maria.gomez@miniaula.com` |
| Estudiante | Lucas Fernández | `lucas.fernandez@miniaula.com` |

## Estructura

```
api/   API REST
web/   Frontend en React
```
