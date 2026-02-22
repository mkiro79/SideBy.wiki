# 📏 Guía de Estilo de Código

Para mantener la consistencia y calidad en un monorepo como **SideBy**, seguimos estándares estrictos de desarrollo. El cumplimiento de estas normas es verificado automáticamente mediante git hooks antes de cada commit.

---

## 🛠️ Herramientas de Calidad
* **ESLint**: Configurado para aplicar reglas de TypeScript y React en ambas aplicaciones (`api` y `client`).
* **Prettier**: Utilizado para el formateo automático del código.
* **Husky & lint-staged**: Ejecutan validaciones de seguridad (detección de secretos) y linting en los archivos modificados antes de permitir un commit.

---

## 📝 Convenciones de TypeScript
* **Tipado Estricto**: Se debe evitar el uso de `any`. Todas las interfaces y tipos deben definirse preferiblemente en la carpeta `types/` o `models/` de cada feature.
* **Clean Architecture (Backend)**: La lógica de negocio debe residir en las entidades del Dominio y Casos de Uso, manteniendo la capa de Infraestructura como meros adaptadores.
* **Modularidad (Frontend)**: Los componentes deben ser funcionales y utilizar Hooks para la lógica. Se fomenta el uso de **Zustand** para estado global y **TanStack Query** para el estado del servidor.

---

## 📂 Nomenclatura
* **Archivos de Componentes**: PascalCase (ej: `DatasetCard.tsx`).
* **Funciones y Variables**: camelCase (ej: `fetchDatasetById`).
* **Interfaces**: PascalCase, sin el prefijo "I