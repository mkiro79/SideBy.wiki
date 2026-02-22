# 🔐 Configuración del Entorno (Dev)

SideBy utiliza variables de entorno para gestionar secretos, conexiones a bases de datos y configuraciones de servicios externos. Debes crear un archivo `.env` en tres ubicaciones distintas.

---

## 1. Raíz del Proyecto (`/.env`)
Define los parámetros para la infraestructura de Docker.

```bash
# MongoDB Root Credentials (Docker)
MONGO_ROOT_USERNAME=admin
MONGO_ROOT_PASSWORD=password123
MONGO_DATABASE=sideby

# Administración
MONGO_EXPRESS_USERNAME=admin
MONGO_EXPRESS_PASSWORD=admin
```
## 2. Backend (/solution-sideby/apps/api/.env)
Define la lógica del servidor, seguridad y conexiones a servicios.

```bash
PORT=3000
NODE_ENV=development

# Conexión a Base de Datos (Docker local)
MONGO_URI=mongodb://admin:password123@localhost:27017/sideby?authSource=admin

# Seguridad y Autenticación
JWT_SECRET=tu_secreto_aleatorio_y_seguro
GOOGLE_CLIENT_ID=tu_google_client_id_aca

# Configuración de Seed (Usuario Administrador inicial)
SEED_ADMIN_EMAIL=ejemplo@dominio.com
SEED_ADMIN_PASSWORD=admin_password_segura
SEED_ADMIN_NAME="Administrador SideBy"

# Integración de IA e Insights
OLLAMA_BASE_URL=http://localhost:11434
INSIGHTS_STRATEGY=rule-engine # Opciones: 'rule-engine' o 'llm'
```
## 3. Frontend (/solution-sideby/apps/client/.env)
Configura los puntos de acceso para la aplicación React.

```bash
# URL de la API (v1)
VITE_API_URL=http://localhost:3000/api/v1

# Cliente de Autenticación Google
VITE_GOOGLE_CLIENT_ID=tu_google_client_id_aca
```
## 🛠️ Instrucciones de Configuración de Google OAuth
Para obtener tu GOOGLE_CLIENT_ID, sigue estos pasos en [Google Cloud Console](https://console.cloud.google.com/):

* Crear Proyecto: Crea un proyecto nuevo llamado "SideBy".

* Pantalla de Consentimiento: Configura la pantalla de consentimiento OAuth como tipo "Externo".

* Credenciales: Crea un "ID de cliente de OAuth 2.0" para Aplicación Web.

URLs Autorizadas:

* Orígenes de JavaScript: http://localhost:5173.

* URIs de redireccionamiento: http://localhost:5173.

Copiar ID: Copia el Client ID generado en los archivos .env de la API y del Client.

## ⚠️ Notas de Seguridad Importantes
* No subir secretos: Los archivos `.env` están **excluidos** del repositorio mediante **.gitignore** para proteger tus credenciales.

* Entornos de Producción: En producción, asegúrate de utilizar un **JWT_SECRET complejo** y contraseñas de base de datos robustas.

* Scripts de Inicio: Una vez configurados estos archivos, puedes iniciar todo el stack con el comando `.\start-app.ps1` en Windows.