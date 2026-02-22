# 🧩 Documentación de la API

La API de SideBy es una interfaz REST robusta que utiliza JSON para la comunicación.

## 📍 Endpoints Principales

### Autenticación
- `POST /api/v1/auth/google`: Intercambio de tokens de Google por sesión local.

### Datasets
- `GET /api/v1/datasets`: Lista los datasets del usuario.
- `POST /api/v1/datasets/upload`: Sube archivos CSV/XLSX para procesamiento.
- `PATCH /api/v1/datasets/:id/mapping`: Actualiza el mapeo de columnas y KPIs.

### Insights
- `GET /api/v1/insights/:datasetId`: Obtiene el análisis automático del dataset.

## 📖 Swagger / OpenAPI
Puedes explorar y probar la API en tiempo real visitando:
👉 `http://localhost:3000/api/docs` (en entorno local)

## 🛡️ Seguridad
- **JWT:** Todas las rutas privadas requieren un Header `Authorization: Bearer <token>`.
- **Rate Limit:** Limitación de peticiones para evitar abusos.