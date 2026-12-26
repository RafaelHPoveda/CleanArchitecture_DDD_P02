# API de alquiler de vehículos

API REST para buscar vehículos disponibles y reservar alquileres, hecha con **.NET 8**. Es un proyecto de práctica para aplicar **Clean Architecture**, **Domain-Driven Design** y **CQRS** con autenticación **JWT**.

## Funcionalidades

- Registro e inicio de sesión con contraseñas cifradas con BCrypt y token JWT.
- Búsqueda de vehículos disponibles entre dos fechas.
- Reserva de un vehículo y consulta de un alquiler.
- Validación de solicitudes y manejo central de errores.
- Migraciones y datos de ejemplo automáticos en desarrollo.

## Arquitectura

```text
src/CleanArchitecture/
├── CleanArchitecture.Domain/          # Entidades, objetos de valor, eventos y reglas de negocio
├── CleanArchitecture.Application/     # Comandos, consultas, validaciones y contratos
├── CleanArchitecture.Infrastructure/  # EF Core, Dapper, repositorios, migraciones y JWT
└── CleanArchitecture.Api/             # Controladores, middleware y configuración
```

Los comandos usan Entity Framework Core. MediatR separa cada caso de uso, y FluentValidation revisa las solicitudes antes de ejecutarlas.

## Tecnologías

C#, ASP.NET Core Web API, Entity Framework Core, Dapper, PostgreSQL, MediatR, FluentValidation, JWT, Swagger y Docker.

## Ejecutar con Docker

1. Clona el repositorio y crea tu archivo de claves:

   ```bash
   git clone https://github.com/RafaelHPoveda/CleanArchitecture_DDD_P02.git
   cd CleanArchitecture_DDD_P02
   cp .env.example .env
   ```

2. Completa `POSTGRES_PASSWORD` y `JWT_SECRET_KEY` en `.env`. La clave JWT debe tener al menos 32 caracteres.

3. Inicia la API y la base de datos:

   ```bash
   docker compose up --build
   ```

4. Abre `http://localhost:9000/swagger`.

En desarrollo se crea un usuario de prueba: `demo@example.com` con la contraseña `Demo1234#.`

## Endpoints

| Método | Ruta | Descripción | Requiere token |
| --- | --- | --- | --- |
| `POST` | `/api/users/register` | Registrar un usuario | No |
| `POST` | `/api/users/login` | Iniciar sesión y obtener el token | No |
| `GET` | `/api/vehiculos/search?startDate=&endDate=` | Buscar vehículos disponibles | Sí |
| `POST` | `/api/alquileres` | Reservar un vehículo | No |
| `GET` | `/api/alquileres/{id}` | Consultar un alquiler | No |
