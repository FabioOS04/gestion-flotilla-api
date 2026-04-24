# Gestión Flotilla — BACKEND API

Proyecto Laravel que expone la API REST del sistema de gestión de flotilla vehicular.

## Requisitos
- PHP 8.2+
- PostgreSQL
- Composer

## Instalación

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
```

## Ejecutar

```bash
php artisan serve --port=8000
```

La API queda disponible en: `http://127.0.0.1:8000/api/v1`

## Dependencias clave
- `laravel/sanctum` — Autenticación por tokens
- Base de datos PostgreSQL con migraciones, seeders, funciones y procedimientos almacenados

## Endpoints principales
- `POST   /api/v1/login` — Login, retorna token
- `POST   /api/v1/logout` — Logout (requiere token)
- `GET    /api/v1/users` — Listar usuarios
- `GET    /api/v1/vehicles` — Listar vehículos
- `GET    /api/v1/trip-requests` — Solicitudes de viaje
- `GET    /api/v1/trips` — Viajes
- `GET    /api/v1/maintenances` — Mantenimientos
- `GET    /api/v1/routes` — Rutas
- `GET    /api/v1/reports/...` — Reportes

## Estructura
```
app/
  Models/          ← Modelos Eloquent (User, Vehicle, Trip, etc.)
  Http/
    Controllers/
      Api/         ← Controladores REST
    Middleware/
      RoleMiddleware.php
    Requests/      ← Form Requests de validación
database/
  migrations/      ← Estructura de la BD
  seeders/         ← Datos iniciales (roles, usuarios)
routes/
  api.php          ← Todas las rutas API
```
