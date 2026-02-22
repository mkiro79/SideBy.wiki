# 🐳 Docker & Contenedores

SideBy utiliza **Docker** y **Docker Compose** para orquestar un entorno de microservicios estandarizado. Esto garantiza que todos los desarrolladores y entornos de despliegue utilicen las mismas versiones de base de datos, motores de IA y herramientas de administración.

---

## 🛠️ Servicios Orquestados

El archivo `docker-compose.yml` en la raíz del proyecto define los siguientes servicios esenciales:

| Servicio | Imagen | Puerto Local | Descripción |
| :--- | :--- | :--- | :--- |
| **MongoDB** | `mongo:6.0` | `27017` | Base de datos principal NoSQL. |
| **Mongo Express** | `mongo-express` | `8081` | Interfaz web para administrar la base de datos. |
| **Ollama** | `ollama/ollama` | `11434` | Motor local para ejecución de LLMs (Insights). |

---

## 🚀 Gestión de la Infraestructura

Para simplificar la operativa, se han incluido scripts de PowerShell que automatizan las tareas comunes de Docker:

### Levantar el entorno
Para iniciar la base de datos, la IA y las aplicaciones simultáneamente:
```powershell
.\start-app.ps1
```
Este script levanta los contenedores en segundo plano (detached mode) y procede a ejecutar el backend y el frontend.

Limpieza Completa
Si necesitas resetear el entorno eliminando volúmenes y datos persistidos:
```bash
.\clean-docker.ps1
```
Este comando ejecuta `docker-compose down -v`, lo que borra todas las bases de datos locales para un inicio limpio.

🏗️ Dockerización de Aplicaciones
Tanto la API como el Cliente cuentan con sus propios archivos de configuración para despliegue independiente:

* Backend (`apps/api/Dockerfile`): Basado en `node:22-alpine` para optimizar el peso de la imagen.

* Frontend (`apps/client/Dockerfile`): Configurado para construir la SPA y servirla de forma eficiente.

* Ignored Files: Ambos módulos incluyen un archivo `.dockerignore` para evitar que `node_modules` o archivos `.env` locales se filtren en la imagen del contenedor.

##🗒️ Notas Operativas
* Logs: Para ver los logs de la base de datos o la IA en tiempo real, usa:
```bash
docker compose logs -f [nombre_del_servicio].
```
* Persistencia: Los datos de MongoDB se almacenan en un volumen gestionado por Docker para que no se pierdan al reiniciar los contenedores.