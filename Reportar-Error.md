# 🐞 Reportar un Error (Bug Report)

Para mantener la estabilidad de **SideBy**, es fundamental reportar los errores de manera detallada. Esto permite al equipo técnico reproducir el fallo y aplicar una solución efectiva rápidamente.

---

## 🔍 Antes de Reportar

1. **Verifica la Consola**: Si el error es en el frontend, abre las herramientas de desarrollador (F12) y revisa si hay mensajes en rojo.
2. **Revisa los Logs**: Si el error es en el backend, revisa la terminal donde corre la API o los logs de Docker.
3. **Consulta Sentry**: SideBy utiliza **Sentry** para capturar excepciones automáticamente. Verifica si el error ya ha sido registrado en el panel de control de Sentry.

---

## 📝 Estructura del Reporte

Al abrir un nuevo *Issue* en GitHub, asegúrate de incluir la siguiente información:

### 1. Descripción Clara
Un resumen conciso de qué está fallando y cuál era el comportamiento esperado.

### 2. Pasos para Reproducir
Indica exactamente qué botones pulsaste o qué archivos subiste. Por ejemplo:
1. Ir a la sección "Subir Dataset".
2. Cargar el archivo `ejemplo.csv`.
3. Hacer clic en "Siguiente" sin mapear la columna X.
4. El sistema muestra un error 500.

### 3. Información del Entorno
* **Navegador**: (ej: Chrome 122, Firefox).
* **Entorno**: (ej: Local con Docker, Producción).
* **Dataset**: Si es posible, adjunta el archivo CSV/XLSX que causó el error (anonimizando datos sensibles).

### 4. Evidencia
* **Capturas de pantalla**: Especialmente útiles para errores visuales en el Dashboard.
* **Logs de la API**: Copia el extracto relevante del log de **Pino** o la traza de error de la terminal.

---

## 🛠️ Herramientas de Diagnóstico Local

Si estás desarrollando localmente, puedes usar estos comandos para obtener más información:

* **Ver logs de Docker**:
  ```bash
  docker compose logs -f api
```
Ejecutar tests: Comprueba si el error rompe alguna prueba existente:

  ```bash
  .\run-tests.ps1
```

##🚀 ¿Qué pasa después?
Una vez reportado, el equipo asignará una etiqueta de prioridad (bug, critical, ui/ux) y comenzará el proceso de corrección siguiendo el flujo de [Estilo de Código](https://www.google.com/search?q=Estilo-Codigo) y [Manual de Deploy](https://www.google.com/search?q=Deployment).
