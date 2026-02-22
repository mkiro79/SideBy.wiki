# 🏗️ Arquitectura del Sistema

SideBy está diseñado siguiendo los principios de **Clean Architecture** y organizado como un **Monorepo** modular.

## 🗂️ Estructura del Monorepo
- **`apps/api`**: Backend RESTful construido con Node.js y Express.
- **`apps/client`**: Aplicación Single Page (SPA) con React y Vite.
- **`packages/`**: (Opcional) Espacio para lógica compartida.

## 🎨 Clean Architecture (Backend)
El backend se divide en capas para asegurar el desacoplamiento:
1. **Dominio (Core):** Entidades de negocio y errores de dominio. Sin dependencias externas.
2. **Aplicación:** Casos de uso (Use Cases) que orquestan la lógica.
3. **Infraestructura:** Implementaciones de persistencia (MongoDB), servicios externos (Sentry, AI) y adaptadores web (Express).

## 💻 Frontend (Modular)
El frontend organiza el código por **Features** (Auth, Dataset, Dashboard), donde cada una contiene sus propios hooks, componentes y servicios, facilitando la escalabilidad.