# 💾 Backend — Modelo de Datos

## Entidades (JPA / Hibernate)

* **`Usuario`**: Implementa `UserDetails`. Tiene rol (`ADMIN` o `CLIENTE`) y datos de envío.
* **`Producto`**: Precio en `BigDecimal`. Talles y galería de imágenes mapeados con `@ElementCollection`.
* **`Pedido`**: Relación N:1 con Usuario y 1:N con DetallePedido. Estado como `EnumType.STRING`.
* **`DetallePedido`**: Línea de pedido (producto, cantidad, talle, subtotal).

## DTOs (Data Transfer Objects)
* **`AuthRequest` / `AuthResponse`**: Para registro y login.
* **`CheckoutRequest`**: Recibe el email del comprador y la lista de items del carrito.

## Repositorios
* Todos extienden de `JpaRepository`.
* `UsuarioRepository` tiene `findByEmail()`.
* `ProductoRepository` tiene `findByCategoria()`.