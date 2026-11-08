# 🔄 Frontend — Contextos

## `AuthContext`
* Mantiene el `token`, `usuario` y `rol`.
* Persiste en `localStorage`.
* Decodifica el JWT con padding base64.
* Provee `isAuthenticated` e `isAdmin`.

## `CartContext`
* Carrito persistido en `localStorage`.
* Usa un `cartItemId` único (ej. `"15-M"`) para diferenciar talles.
* Calcula totales (`totalItems` y `totalPrecio`) automáticamente.

## `ProductosContext`
* Fuente única de verdad del catálogo.
* Hace el fetch inicial (`GET /productos`).
* Tiene mutadores locales (`addLocal`, `updateLocal`, `removeLocal`) para que el Admin vea los cambios al instante sin recargar.