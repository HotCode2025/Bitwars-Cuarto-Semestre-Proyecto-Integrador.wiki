# 🔀 Flujos Principales

## 1. Registro / Login
* El usuario se registra.
* El backend encripta la contraseña con **BCrypt**, guarda en DB y devuelve un **JWT**.
* El frontend guarda el JWT en `localStorage`.

## 2. Compra (Checkout)
1. Usuario va al carrito y toca "Pagar".
2. `Cart.jsx` llama a `POST /api/pagos/crear-preferencia`.
3. El backend guarda el pedido como `PENDIENTE` y devuelve el `initPoint` de Mercado Pago.
4. El frontend redirige a MP.

## 3. Confirmación (Webhook)
1. El usuario paga en MP.
2. MP llama a nuestro endpoint `POST /api/pagos/webhook`.
3. Consultamos el pago real a la API de MP.
4. Si es `approved`, llamamos a `PedidoService.confirmarPago()`.
5. Se cambia el estado a `PAGADO` y se descuenta el stock (idempotente).
6. MP redirige al usuario a `/pago-exitoso`.