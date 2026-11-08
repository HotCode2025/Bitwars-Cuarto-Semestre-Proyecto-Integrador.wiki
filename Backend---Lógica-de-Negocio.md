# 🧠 Backend — Lógica de Negocio

Los **services** contienen las reglas del negocio y orquestan las operaciones.

## `PedidoService`

### `crearPedidoPendiente()`
1. Busca al usuario.
2. Recorre los items del carrito y verifica el stock real.
3. **Usa el precio de la base de datos, no el del frontend** (seguridad).
4. Calcula subtotales con `BigDecimal`.
5. Guarda el pedido en estado `PENDIENTE`.

### `confirmarPago(Long pedidoId)`
1. Busca el pedido.
2. **Idempotencia:** si ya está `PAGADO`, retorna sin hacer nada (evita doble descuento).
3. Cambia el estado a `PAGADO`.
4. Descuenta el stock de cada producto.
5. Todo envuelto en `@Transactional` (si falla algo, se revierte todo).

## `ProductoService`
* Implementa el CRUD de productos.
* Si se intenta borrar un producto con ventas, captura el error de FK (`DataIntegrityViolationException`) y lanza `ProductoConVentasException` (HTTP 409).