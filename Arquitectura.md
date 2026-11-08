# 🏗️ Arquitectura del Sistema

Nuestra arquitectura es **Cliente-Servidor**, separando estrictamente el Frontend (SPA) del Backend (API REST).

```text
┌─────────────────┐      Peticiones HTTP      ┌─────────────────┐
│   Frontend SPA  │ ────────────────────────► │  Backend REST   │
│   React + Vite  │                           │  Spring Boot    │
│    (Vercel)     │ ◄──────────────────────── │    (Render)     │
└─────────────────┘      Respuestas JSON      └─────────────────┘
        │                                             │
        ▼                                             ▼
   localStorage                                 ┌──────────────┐
   • token JWT                                  │  PostgreSQL  │
   • carrito                                    │   (Neon)     │
                                                └──────────────┘


🧩 Capas del Backend

    Controllers: Reciben las peticiones HTTP, validan permisos (@PreAuthorize) y delegan.

    Services: Contienen la lógica de negocio, cálculos matemáticos y transacciones (@Transactional).

    Repositories: Interfaces de Spring Data JPA para comunicarse con PostgreSQL.

    Models / DTOs: Entidades de la base de datos y objetos de transferencia de datos.

🎨 Capas del Frontend

    Contexts: Estado global (AuthContext, CartContext, ProductosContext).

    Pages: Componentes que representan una ruta completa (Home, Cart, Admin).

    Components: UI reutilizable (Visor 360°, SplashScreen).

    Services: Cliente Axios centralizado (api.js) con interceptores para el token.

