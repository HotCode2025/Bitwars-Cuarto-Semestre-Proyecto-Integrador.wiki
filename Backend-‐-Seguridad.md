# 🔐 Backend — Seguridad

## Componentes

* **`SecurityConfig.java`**: Configuración central de Spring Security.
* **`JwtAuthenticationFilter.java`**: Filtro que valida el JWT en cada request.
* **`JwtService.java`**: Generación y validación de tokens.
* **`UserDetailsServiceImpl.java`**: Carga usuarios desde la DB para Spring Security.

## Flujo de Autenticación

1. El usuario se loguea en `/api/auth/login`.
2. `AuthService` verifica las credenciales con `AuthenticationManager` y BCrypt.
3. Si es correcto, `JwtService` genera un token firmado con HS256 que dura 24 horas.
4. El frontend guarda el token en `localStorage`.
5. En cada petición, el `JwtAuthenticationFilter` lee el header `Authorization: Bearer <token>`, valida la firma y expiración, y autentica al usuario en el `SecurityContextHolder`.
6. Los endpoints protegidos con `@PreAuthorize("hasRole('ADMIN')")` verifican que el usuario tenga el rol necesario.