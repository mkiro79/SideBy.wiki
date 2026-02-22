# 📂 Estructura del Proyecto

El repositorio está organizado como un **monorepo** donde la lógica de negocio y la interfaz están claramente separadas en la carpeta `solution-sideby/apps/`.

---

## 🌐 Frontend (`apps/client`)

La aplicación React sigue una estructura orientada a **Features** (funcionalidades), lo que permite que cada módulo sea autónomo y escalable.

* **`src/features/`**: Es el corazón del cliente. Cada carpeta (ej: `auth`, `dataset`, `dashboard`) contiene su propia lógica, componentes visuales, hooks y servicios específicos.
* **`src/infrastructure/`**: Contiene la configuración de herramientas externas, como el `queryClient` para TanStack Query y los repositorios de API.
* **`src/shared/`**: Componentes reutilizables en toda la aplicación (UI básica como botones e inputs), servicios globales como notificaciones (toast) y utilidades comunes.
* **`src/router/`**: Definición de las rutas de la aplicación y protección de rutas privadas mediante `ProtectedRoute`.
* **`src/config/`**: Constantes y configuraciones globales (contacto, flags de funcionalidades, etc.).

---

## ⚙️ Backend (`apps/api`)

El backend está diseñado bajo los principios de **Clean Architecture**, separando las responsabilidades en capas para facilitar el testing y el mantenimiento.

* **`src/core/` (Domain)**: Contiene las entidades de negocio (como `User` o `Dataset`) y los errores de dominio. Es la capa más interna y no depende de ninguna librería externa.
* **`src/application/`**: Implementa los **Casos de Uso** (Use Cases). Aquí reside la lógica de orquestación, como la creación de un dataset o la generación de insights.
* **`src/infrastructure/`**: Adaptadores para el mundo exterior. Incluye la persistencia (Mongoose/MongoDB), la integración con IA (Ollama/LLM), el logging y la documentación con OpenAPI/Swagger.
* **`src/modules/`**: Organización técnica que agrupa `core`, `application` e `infrastructure` por dominio de negocio (ej: `auth`, `datasets`, `insights`).
* **`src/middleware/`**: Funciones de Express para manejo de errores, validación de autenticación JWT y control de tasa (rate limiting).
* **`src/v1/`**: Definición de las rutas de la API versión 1