# 🌐 Backend — API REST

**Base URL:** `https://bitwars-backend-latest.onrender.com/api`

## Endpoints Principales

### Autenticación (`/api/auth`)
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| POST | `/register` | ❌ | Registro de usuario |
| POST | `/login` | ❌ | Login y obtención de JWT |

### Productos (`/api/productos`)
| Método | Endpoint | Auth | Rol | Descripción |
|--------|----------|------|-----|-------------|
| GET | `/` | ❌ | — | Lista todos los productos |
| GET | `/{id}` | ✅ | — | Obtiene un producto por ID |
| POST | `/` | ✅ | ADMIN | Crea un producto |
| PUT | `/{id}` | ✅ | ADMIN | Actualiza un producto |
| DELETE | `/{id}` | ✅ | ADMIN | Elimina un producto |

### Pagos (`/api/pagos`)
| Método | Endpoint | Auth | Descripción |
|--------|----------|------|-------------|
| POST | `/crear-preferencia` | ✅ | Crea preferencia en MP y devuelve `init_point` |
| POST | `/webhook` | ❌ | Recibe notificaciones de Mercado Pago |

## Manejo de Errores
Todas las excepciones son capturadas por `GlobalExceptionHandler` y devueltas como JSON:
`{ "error": "Mensaje descriptivo" }`
* **400**: Errores de validación (ej. DNI inválido).
* **401**: Credenciales incorrectas.
* **403**: Sin permisos de administrador.
* **404**: Producto no encontrado.
* **409**: Conflicto (ej. borrar producto con ventas).
* **500**: Error interno del servidor.