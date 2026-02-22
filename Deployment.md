# 📦 Manual de Despliegue

SideBy utiliza un flujo de trabajo profesional basado en **GitHub Actions** para automatizar las pruebas, la validación de calidad y la generación de releases.

---

## 🚀 Flujo de CI/CD (GitHub Actions)

El proyecto cuenta con un pipeline automatizado definido en `.github/workflows/release-ci-cd.yml` que se activa en ramas `main` y `release/**`.

### 1. Quality Gates (Validación)
Antes de cualquier despliegue, el sistema ejecuta automáticamente:
* **Linting**: Verifica que el código cumpla con los estándares definidos para API y Client.
* **Testing**: Ejecuta la suite de pruebas unitarias e integración con Vitest.
* **Build Check**: Valida que tanto el backend (Node.js) como el frontend (Vite) compilen correctamente.

### 2. Gestión de Releases
SideBy utiliza **Versionado Semántico (SemVer)**. El proceso para crear una nueva versión es:
1. Crear una rama desde `main` con el formato `release/vX.Y.Z`.
2. El pipeline generará automáticamente los artefactos necesarios si las validaciones pasan con éxito.
3. Se recomienda revisar el archivo `CHANGELOG.md` para documentar los cambios antes del merge final.

---

## 🐳 Despliegue con Docker (Producción)

Para desplegar en un servidor de producción (VPS o Cloud), sigue estos pasos:

### Preparación de Imágenes
Puedes construir las imágenes de producción optimizadas utilizando los Dockerfiles específicos:
* **API**: `solution-sideby/apps/api/Dockerfile` (basado en Alpine para ligereza).
* **Client**: `solution-sideby/apps/client/Dockerfile` (preparado para servir archivos estáticos).

### Comandos de Despliegue
```bash
# Construir e iniciar en modo producción
docker compose -f docker-compose.yml up --build -d
```

## 🛠️ Variables de Producción Críticas
Al desplegar, es vital asegurar que el entorno de producción tenga configuradas las siguientes variables (distintas a las de desarrollo):

* Seguridad: `JWT_SECRET` debe ser una cadena aleatoria de alta entropía.

* Base de Datos: `MONGO_URI` debe apuntar a una instancia protegida (con autenticación habilitada).

* Observabilidad: Asegúrate de que las credenciales de Sentry estén configuradas para el monitoreo de errores en tiempo real.

* Auth: Los IDs de cliente de Google deben coincidir con las URLs de producción autorizadas en la consola de Google Cloud.

## 📈 Estrategia de Monitoreo
Una vez desplegado, el estado del sistema puede verificarse mediante:

* Health Check: Endpoint `GET /health` para monitoreo de uptime.

* Logs: Utiliza `docker compose logs -f api` para supervisar eventos en el backend.

* Sentry Dashboard: Para rastrear excepciones y rendimiento (tracing) tanto en el cliente como en el servidor. _(Actualmente en desarrollo)_

