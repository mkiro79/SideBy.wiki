# 📋 Requisitos del Sistema

Para asegurar el correcto funcionamiento de **SideBy** tanto en desarrollo como en ejecución mediante contenedores, tu sistema debe cumplir con los siguientes requisitos técnicos.

---

## 🛠️ Entorno de Desarrollo (Local)

Si planeas ejecutar el proyecto instalando las dependencias directamente en tu máquina, necesitas:

* **Node.js**: Versión 22.x o superior (LTS recomendada).
* **npm**: Versión 10.x o superior.
* **Sistema Operativo**: 
    * **Windows**: Requiere PowerShell 5.1+ para ejecutar los scripts de automatización (`.ps1`).
    * **Linux/macOS**: Compatible con ejecución vía terminal estándar.

---

## 🐳 Virtualización y Contenedores

La forma recomendada de desplegar SideBy es mediante Docker, lo que simplifica la gestión de bases de datos y servicios de IA.

* **Docker Desktop**: Instalado y en funcionamiento.
* **Recursos de Hardware (Mínimos)**:
    * **RAM**: 4GB libres (8GB recomendados si se utiliza el motor de IA Ollama).
    * **Espacio en Disco**: 2GB para las imágenes de Docker iniciales.

---

## ☁️ Dependencias de Terceros

Para habilitar todas las funcionalidades de la plataforma, se requieren las siguientes configuraciones externas:

* **Google Cloud Console**: Necesario para obtener un `GOOGLE_CLIENT_ID` y habilitar el login con Google OAuth2.
* **Conexión a Internet**: Requerida para la validación de tokens de Google y descarga de librerías.
* **Ollama (Opcional)**: Si deseas ejecutar insights de IA localmente, el servicio Ollama debe estar accesible en el puerto `11434`.

---

## 🗄️ Base de Datos

* **MongoDB**: El sistema utiliza MongoDB como persistencia principal. 
    * En modo Docker, se configura automáticamente.
    * En modo manual, se requiere una instancia de MongoDB (local o Atlas) y su correspondiente cadena de conexión en las variables de entorno.

---

## 🌐 Navegadores Compatibles

Al ser una aplicación moderna basada en **React 19** y **Tailwind CSS**, se recomienda el uso de versiones actualizadas de:
* Google Chrome / Chromium.
* Mozilla Firefox.
* Microsoft Edge.
* Safari.