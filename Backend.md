# ⚙️ Backend

API REST construida con **Spring Boot 3.2.4** sobre **Java 17**.

## Estructura de paquetes

```text
com.bitwars.ecommerce
├── config/           ← Seguridad, filtros JWT
├── controllers/      ← Endpoints REST
├── dto/              ← Contratos de entrada
├── exceptions/       ← Excepciones de dominio
├── models/           ← Entidades JPA y DTOs
├── repositories/     ← Acceso a datos
├── services/         ← Lógica de negocio
└── EcommerceApplication.java  ← Punto de entrada


Documentación por capa

    [[Backend - Seguridad]]

    [[Backend - API REST]]

    [[Backend - Lógica de Negocio]]

    [[Backend - Modelo de Datos]]