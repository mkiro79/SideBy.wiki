# 🚀 Primeros Pasos

Esta guía te ayudará a tener una instancia local de SideBy funcionando en minutos.

## 📋 Prerrequisitos
- **Node.js**: v22 o superior.
- **Docker Desktop**: Necesario para la base de datos y servicios auxiliares.
- **NPM**: v10 o superior.

## 🛠️ Instalación Rápida

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/mkiro79/SideBy.git](https://github.com/mkiro79/SideBy.git)
   cd SideBy
2. **Instalar dependencias del Monorepo:**
   ```bash
   npm install
## 🗃️ Configurar Entorno:
Copia los archivos de ejemplo y rellena tus credenciales (especialmente las de Google OAuth):

* `./.env`
* `./solution-sideby/apps/api/.env`
* `./solution-sideby/apps/client/.env`


## 🚀 Levantar el proyecto (Recomendado):
Si usas Windows, ejecuta el script automatizado:
   ```bash
   .\start-app.ps1
```
**Esto levantará el cliente (5173), la API (3000), MongoDB y Ollama vía Docker.**

## 🔑 Acceso Inicial
Una vez levantado, el script de seed creará un usuario administrador si configuraste las variables SEED_ADMIN_* en la API.
_** El acceso esta actualmente en desarrollo_