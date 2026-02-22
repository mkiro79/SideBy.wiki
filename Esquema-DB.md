# 🗄️ Esquema de la Base de Datos

SideBy utiliza **MongoDB** como base de datos NoSQL, lo que permite una estructura de documentos flexible necesaria para manejar datasets con diferentes columnas y formatos. A continuación se detallan las colecciones principales y su propósito.

---

## 1. Colección: `Users`
Gestiona la identidad de los usuarios y sus permisos dentro de la plataforma.

* **Campos principales:**
    * `email`: Correo electrónico único del usuario.
    * `googleId`: Identificador para la autenticación vía Google OAuth2.
    * `name`: Nombre completo extraído del perfil de Google.
    * `role`: Define los permisos (`user` o `admin`).
    * `plan`: Nivel de suscripción (`free` o `pro`) para control de límites.

---

## 2. Colección: `Datasets`
Es el núcleo de la aplicación. Almacena tanto la configuración del análisis como los datos procesados para la comparación.

* **Configuración y Metadatos:**
    * `name`: Nombre descriptivo asignado por el usuario.
    * `owner`: Referencia al `UserId` que creó el dataset.
    * `mapping`: Objeto que define qué columnas son dimensiones (categorías), cuáles son KPIs (métricas) y sus formatos (moneda, porcentaje, etc.).
* **Almacenamiento de Datos:**
    * `data`: Array de objetos que contiene los registros unificados.
    * `_source_group`: Etiqueta interna en cada registro para diferenciar si pertenece al "Periodo A" (actual) o "Periodo B" (anterior).

---

## 3. Colección: `InsightsCache`
Utilizada para mejorar el rendimiento y evitar llamadas redundantes a motores de reglas o LLM (Ollama).

* **Campos principales:**
    * `datasetId`: Referencia al dataset analizado.
    * `filtersHash`: Hash de los filtros aplicados para validar si el insight sigue siendo vigente.
    * `content`: El resultado del análisis generado (texto o JSON).
    * `updatedAt`: Fecha de generación para control de expiración de caché.

---

## 🛠️ Consideraciones Técnicas
* **Validación:** Todos los esquemas están protegidos por validaciones de **Mongoose** en la capa de infraestructura y por **Zod** en la capa de entrada de datos.
* **Flexibilidad:** Gracias a MongoDB, el array `data` en la colección de Datasets no tiene un esquema rígido, lo que permite comparar cualquier tipo de archivo CSV o Excel tras el proceso de mapeo.
* **Administración:** Puedes visualizar estos datos en tiempo real usando **Mongo Express** en `http://localhost:8081` cuando levantas el entorno con Docker.