# Kanban Board API

API REST para un tablero Kanban de tres etapas, hecha con Laravel 11 y SQLite.

| Método | Ruta | Cuerpo | Responde |
|---|---|---|---|
| GET | `/api/boards` | | 200 y todas las tareas |
| POST | `/api/boards` | `title`, `stage` | 201 y la tarea |
| PUT | `/api/boards/{id}` | `title`, `stage` | 200 y la tarea |

`stage` es 1, 2 o 3. Si falta un dato o no es válido, responde 400.

## Correrlo en tu máquina

Necesita PHP 8.2 y Composer.

```bash
git clone https://github.com/yosoymitxel/KanbanBoardAPI
cd KanbanBoardAPI
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Queda en http://localhost:8000. Para probarla, importá `KanbanBoardAPI.postman_collection.json` en Postman.
