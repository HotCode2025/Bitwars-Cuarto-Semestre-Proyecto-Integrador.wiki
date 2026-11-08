# 👥 El Equipo Bitwars

Este proyecto fue desarrollado de forma colaborativa dividiendo las responsabilidades por áreas clave:

### 🗄️ Franchesco Cornachione  - Modelo de Datos y Persistencia
* Diseñó las entidades JPA (`Usuario`, `Producto`, `Pedido`, `DetallePedido`).
* Configuró las relaciones y las tablas secundarias para talles e imágenes.
* Creó los Repositorios y las excepciones de dominio.

### 🧠 Pablo García - Lógica de Negocio y Servicios
* Implementó `AuthService`, `JwtService` y `PedidoService`.
* Desarrolló la idempotencia en la confirmación de pagos.
* Manejó las transacciones (`@Transactional`) y validaciones de stock.

### 🎨 Valentín Castillo - Contextos y Componentes Visuales
* Creó el estado global (`AuthContext`, `CartContext`, `ProductosContext`).
* Desarrolló el visor 360° con Canvas y la pantalla de carga animada.

### 📱 Tomás Vilche - Páginas y Cliente HTTP
* Maquetó todas las vistas (Home, Login, Cart, Admin, PaymentResult).
* Centralizó las peticiones al backend con Axios (`api.js`).
* Implementó las validaciones de formularios y feedback visual.

### 🛡️ Damián Adolfo Ponce de León - Seguridad, Controllers y Stack
* Configuró Spring Security, CORS y el filtro JWT.
* Desarrolló los controladores REST, incluyendo el webhook de Mercado Pago.
* Centralizó el manejo de errores con `GlobalExceptionHandler`.