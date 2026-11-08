# 🚀 Deployment & Infraestructura

El proyecto está desplegado 100% en la nube.

| Componente | Proveedor | URL |
| :--- | :--- | :--- |
| **Frontend** | Vercel | [bitwars-sport.vercel.app](https://bitwars-sport.vercel.app/) |
| **Backend** | Render | `https://bitwars-backend-latest.onrender.com` |
| **Base de Datos** | Neon | (PostgreSQL Serverless) |
| **Imágenes** | Cloudinary | (CDN) |

## 🛡️ El truco de UptimeRobot

Render tiene una política de "Free Tier" que duerme los servidores tras 15 minutos de inactividad. Despertarlo tarda ~50 segundos, lo cual arruinaría la experiencia del usuario en la demo.

**Solución:** Configuramos **UptimeRobot** para que haga un `GET` a nuestra API cada 5 minutos. Así, el backend nunca se duerme y la demo carga instantáneamente.

* **Monitor:** HTTP(s)
* **URL:** `https://bitwars-backend-latest.onrender.com/api/productos`
* **Intervalo:** Cada 5 minutos

## 🔄 Flujo de CI/CD
1. Hacemos `git push` a la rama `main`.
2. **Vercel** detecta el cambio, hace el build de React y lo publica.
3. **Render** detecta el cambio, compila el `.jar` de Java con Maven y lo despliega.