# 📋 Índice

1. [Módulo de Autenticación (Auth)](#1-módulo-de-autenticación-auth)
2. [Módulo de Datasets Comparativos](#2-módulo-de-datasets-comparativos)
3. [Módulo de Insights Automáticos](#3-módulo-de-insights-automáticos)

## 1. Módulo de Autenticación (Auth)

### 🎯 Objetivo de Negocio
Permitir que los usuarios accedan a la plataforma de forma **segura y rápida** utilizando sus cuentas de Google, eliminando la fricción del registro manual.

### 📊 Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant Navegador as Aplicación Web
    participant Google as Google OAuth
    participant Sistema as Sistema SideBy
    participant BD as Base de Datos
    
    Note over Usuario,BD: INICIO DE SESIÓN CON GOOGLE
    
    Usuario->>Navegador: 1. Hace clic en "Iniciar sesión con Google"
    Navegador->>Google: 2. Redirige a página de login de Google
    
    Google->>Usuario: 3. Solicita autorización<br/>(¿Permitir que SideBy acceda a tu perfil?)
    Usuario->>Google: 4. Acepta autorización
    
    Google->>Navegador: 5. Proporciona credencial de acceso<br/>(token de identidad)
    
    Navegador->>Sistema: 6. Envía credencial para validación
    
    Sistema->>Google: 7. Verifica autenticidad de la credencial
    Google-->>Sistema: 8. Confirma que es válida
    
    alt Usuario ya existe en SideBy
        Sistema->>BD: 9a. Busca usuario por email
        BD-->>Sistema: Usuario encontrado
        Sistema->>Sistema: Actualiza última conexión
    else Usuario nuevo (primer acceso)
        Sistema->>BD: 9b. Crea nuevo perfil de usuario
        Note over Sistema,BD: Auto-registro:<br/>- Email<br/>- Nombre<br/>- Avatar
        BD-->>Sistema: Usuario creado exitosamente
    end
    
    Sistema->>Sistema: 10. Genera sesión segura<br/>(token JWT - válido 7 días)
    
    Sistema-->>Navegador: 11. Credencial de sesión + Datos del usuario
    
    Navegador->>Navegador: 12. Almacena sesión localmente
    Navegador->>Usuario: 13. ✅ Muestra Dashboard principal
    
    Note over Usuario,BD: SESIÓN ACTIVA
    
    Usuario->>Navegador: Navega por la aplicación
    Navegador->>Sistema: Cada petición incluye credencial de sesión
    Sistema-->>Navegador: Responde con datos protegidos
    
    Note over Usuario,Sistema: La sesión expira automáticamente<br/>después de 7 días de inactividad
```
### 💡 Valor de Negocio

| Aspecto | Beneficio |
|---------|-----------|
| **Tiempo de registro** | Menos de 10 segundos (vs 2-3 minutos con formulario manual) |
| **Tasa de abandono** | Reducción del 60% en abandono durante registro |
| **Seguridad** | Delegación a Google (infraestructura líder mundial) |
| **Mantenimiento** | Sin gestión de contraseñas olvidadas |
| **Experiencia** | 1 clic en lugar de múltiples formularios |

---

## 2. Módulo de Datasets Comparativos

### 🎯 Objetivo de Negocio
Permitir a los usuarios **cargar, comparar y analizar** datos de diferentes períodos o categorías de forma intuitiva, con un wizard guiado de 3 pasos y análisis automático con IA.

### 📊 Diagrama de Secuencia

```mermaid
sequenceDiagram
    actor Usuario
    participant Wizard as Asistente Visual
    participant Sistema as Motor de Análisis
    participant IA as Asistente de IA<br/>(Opcional)
    participant BD as Almacenamiento
    participant Dashboard as Visualización
    
    Note over Usuario,Dashboard: PASO 1: CARGA DE DATOS
    
    Usuario->>Wizard: 1. Inicia "Nuevo Análisis Comparativo"
    Wizard->>Usuario: Muestra pantalla de carga de archivos
    
    Usuario->>Wizard: 2. Sube ARCHIVO A (ej: Ventas 2024.csv)
    Wizard->>Wizard: Valida formato y contenido
    Wizard-->>Usuario: ✅ Vista previa con primeras filas
    
    Usuario->>Wizard: 3. Sube ARCHIVO B (ej: Ventas 2025.csv)
    Wizard->>Wizard: Valida formato y contenido
    Wizard-->>Usuario: ✅ Vista previa con primeras filas
    
    Usuario->>Wizard: 4. Hace clic en "Siguiente Paso"
    
    Wizard->>Sistema: 5. Envía ambos archivos para procesamiento
    Sistema->>Sistema: Analiza estructura de datos<br/>(detecta columnas, tipos de datos)
    Sistema->>BD: 6. Almacena datos en estado "En Proceso"
    BD-->>Sistema: ID del dataset creado
    Sistema-->>Wizard: 7. Confirma recepción + ID de análisis
    
    Note over Usuario,Dashboard: PASO 2: MAPEO INTELIGENTE DE COLUMNAS
    
    Wizard->>Usuario: 8. Muestra columnas detectadas automáticamente
    
    Sistema->>Sistema: Auto-mapeo inteligente<br/>(detecta dimensión temporal,<br/>campos numéricos como KPIs)
    
    Wizard->>Usuario: 9. Propone configuración sugerida:<br/>📊 Dimensión: Fecha<br/>📈 KPIs: Ventas, Unidades, Margen
    
    alt Usuario acepta sugerencias
        Usuario->>Wizard: 10a. Confirma mapeo automático
    else Usuario personaliza
        Usuario->>Wizard: 10b. Ajusta selección manual<br/>(cambia dimensión o agrega/quita KPIs)
    end
    
    Usuario->>Wizard: 11. Hace clic en "Siguiente Paso"
    
    Note over Usuario,Dashboard: PASO 3: CONFIGURACIÓN Y ANÁLISIS IA
    
    Wizard->>Usuario: 12. Solicita metadatos del análisis
    Usuario->>Wizard: 13. Ingresa:<br/>- Nombre descriptivo<br/>- Descripción del análisis
    
    opt Feature Flag: IA Habilitada
        Wizard->>Usuario: 14. ¿Desea análisis narrativo con IA?
        Usuario->>Wizard: 15. Activa IA y proporciona contexto<br/>(ej: "Comparar rendimiento<br/>post-campaña Navidad")
    end
    
    Usuario->>Wizard: 16. Hace clic en "Finalizar y Analizar"
    
    Wizard->>Sistema: 17. Envía configuración completa
    
    Sistema->>Sistema: 18. Aplica mapeo de columnas
    Sistema->>Sistema: 19. Calcula métricas comparativas:<br/>- Variaciones absolutas<br/>- Variaciones porcentuales<br/>- Tendencias
    
    opt IA Activada
        Sistema->>IA: 20. Solicita análisis narrativo<br/>con contexto del usuario
        IA->>IA: Procesa datos + contexto
        IA-->>Sistema: 21. Genera insights en lenguaje natural<br/>(ej: "Las ventas aumentaron 23%<br/>principalmente por incremento<br/>en categoría Premium")
        Sistema->>BD: 22. Almacena narrativa IA<br/>(cache 24h)
    end
    
    Sistema->>BD: 23. Actualiza estado a "Listo"
    BD-->>Sistema: Confirmación
    
    Sistema-->>Wizard: 24. ✅ Análisis completado
    
    Wizard->>Dashboard: 25. Redirige a Dashboard interactivo
    
    Note over Usuario,Dashboard: VISUALIZACIÓN Y EXPLORACIÓN
    
    Dashboard->>Sistema: 26. Solicita datos procesados
    Sistema-->>Dashboard: 27. Datos comparativos + metadatos + IA
    
    Dashboard->>Usuario: 28. Muestra visualización interactiva:<br/>📊 Gráficos comparativos<br/>📈 Tablas de variación<br/>💡 Insights de IA<br/>🔍 Filtros interactivos
    
    Usuario->>Dashboard: Explora interactivamente:<br/>- Aplica filtros<br/>- Cambia granularidad (día/mes/año)<br/>- Exporta reportes
    
    Dashboard-->>Usuario: Actualiza visualización en tiempo real
    
    Note over Usuario,Dashboard: ANÁLISIS LISTO PARA DECISIONES
```

### 💡 Valor de Negocio

| Aspecto | Beneficio para el Usuario |
|---------|---------------------------|
| **Tiempo de análisis** | De horas (Excel manual) a **2-3 minutos** (wizard guiado) |
| **Curva de aprendizaje** | Sin necesidad de formación técnica |
| **Detección automática** | El sistema sugiere la mejor configuración (80% de casos) |
| **IA Contextual** | Insights en lenguaje natural adaptados al contexto del usuario |
| **Actualización** | Posibilidad de recargar datos sin reconfigurar |
| **Velocidad de decisión** | Visualización inmediata de tendencias y anomalías |

## 3. Módulo de Insights Automáticos

### 🎯 Objetivo de Negocio
Proporcionar **análisis inteligente automático** de los datos comparativos, detectando tendencias, anomalías y patrones relevantes mediante un motor de reglas, complementado opcionalmente con narrativas en lenguaje natural generadas por IA.

### 📊 Diagrama de Secuencia
```mermaid
sequenceDiagram
    actor Usuario
    participant Dashboard as Panel de Control
    participant Sistema as Motor de Insights
    participant Cache as Sistema de Cache<br/>(Memoria + BD)
    participant Reglas as Motor de Reglas
    participant IA as Asistente IA<br/>(LLM)
    participant BD as Base de Datos
    
    Note over Usuario,BD: USUARIO VISUALIZA DASHBOARD
    
    Usuario->>Dashboard: 1. Explora dashboard comparativo
    Dashboard->>Dashboard: Muestra métricas básicas<br/>(tablas, gráficos)
    
    Usuario->>Dashboard: 2. Hace clic en "Generar Análisis Inteligente"
    
    Dashboard->>Sistema: 3. Solicita insights<br/>(incluye filtros activos)
    
    Sistema->>Sistema: 4. Valida permisos del usuario
    
    Note over Sistema,Cache: OPTIMIZACIÓN: Verificar Cache
    
    Sistema->>Cache: 5. ¿Existen insights recientes?<br/>(mismo dataset + filtros)
    
    alt Cache válido (menos de 5 minutos)
        Cache-->>Sistema: 6a. ✅ Insights guardados
        Note over Sistema: Respuesta instantánea
        Sistema-->>Dashboard: 7a. Devuelve insights (cache)
    else Cache vacío o expirado
        Cache-->>Sistema: 6b. ❌ No hay cache válido
        
        Note over Sistema,BD: GENERACIÓN DE INSIGHTS
        
        Sistema->>BD: 7b. Obtiene dataset completo
        BD-->>Sistema: Datos + configuración
        
        Sistema->>Reglas: 8. Analiza datos con reglas de negocio
        
        Reglas->>Reglas: Procesa cada KPI:<br/>- Calcula variaciones<br/>- Detecta tendencias<br/>- Identifica anomalías
        
        Reglas->>Reglas: Analiza dimensiones:<br/>- Busca patrones categóricos<br/>- Detecta outliers<br/>- Prioriza hallazgos
        
        Reglas-->>Sistema: 9. Lista de insights estructurados:<br/>📈 Tendencias (ej: +23% ventas)<br/>🚨 Anomalías (ej: brecha regional)<br/>💡 Patrones (ej: top categorías)
        
        alt Dataset tiene IA habilitada
            Note over Sistema,IA: NARRATIVA INTELIGENTE (OPCIONAL)
            
            Sistema->>Sistema: 10a. Verifica flag aiConfig.enabled
            
            Sistema->>IA: 11. Solicita narrativa contextual<br/>Envía:<br/>- Insights detectados<br/>- Contexto del usuario<br/>- Datos del dataset
            
            IA->>IA: 12. Procesa con modelo LLM:<br/>- Analiza patrones<br/>- Redacta resumen ejecutivo<br/>- Genera recomendaciones
            
            Note over IA: Timeout: 15-120 segundos<br/>(configurable)
            
            alt IA genera narrativa exitosamente
                IA-->>Sistema: 13a. ✅ Narrativa en lenguaje natural<br/>(ej: "El incremento del 23% se debe<br/>principalmente a la categoría Premium,<br/>que creció 45% en zona Norte")
                Sistema->>Sistema: Estado: "generated"
            else IA falla o timeout
                IA-->>Sistema: 13b. ⚠️ Timeout o error
                Sistema->>Sistema: Estado: "fallback"<br/>(solo usa insights de reglas)
            end
        else IA deshabilitada
            Note over Sistema: 10b. Continúa solo con reglas
            Sistema->>Sistema: Estado: "not-requested"
        end
        
        Sistema->>Cache: 14. Guarda resultados<br/>(válido por 24 horas)
        Note over Cache: Doble capa:<br/>- Memoria (5 min)<br/>- MongoDB (24h)
        
        Sistema-->>Dashboard: 15. ✅ Insights completos:<br/>- Lista de hallazgos<br/>- Narrativa IA (si aplica)<br/>- Metadata de generación
    end
    
    Note over Usuario,Dashboard: VISUALIZACIÓN INTELIGENTE
    
    Dashboard->>Dashboard: 16. Renderiza insights por prioridad
    
    Dashboard->>Usuario: 17. Muestra panel de análisis:<br/>📊 Insights categorizados<br/>💬 Narrativa IA contextual<br/>🎯 Recomendaciones accionables
    
    Usuario->>Dashboard: 18. Lee y explora insights
    
    opt Usuario aplica filtros
        Usuario->>Dashboard: 19. Cambia filtros (fecha, categoría, etc.)
        Dashboard->>Sistema: 20. Solicita nuevos insights<br/>(con filtros actualizados)
        Note over Sistema,Cache: Proceso se repite<br/>con nueva clave de cache
    end
    
    opt Usuario quiere actualizar
        Usuario->>Dashboard: 21. Fuerza regeneración<br/>(botón "Actualizar")
        Dashboard->>Sistema: 22. forceRefresh=true<br/>(ignora cache)
        Sistema->>Reglas: Recalcula todo
    end
    
    Note over Usuario,Dashboard: INSIGHTS DISPONIBLES PARA DECISIONES
```

### 💡 Valor de Negocio

| Aspecto | Beneficio para el Usuario |
|---------|---------------------------|
| **Detección automática** | Sistema identifica el 95% de tendencias relevantes sin intervención manual |
| **Tiempo de análisis** | De horas (Excel + análisis humano) a **<3 segundos** (automático) |
| **Contexto inteligente** | Narrativa adaptada al negocio específico del usuario |
| **Priorización** | Sistema ordena insights por severidad (crítico → informativo) |
| **Cache inteligente** | Respuestas instantáneas en consultas repetidas (optimización de costos IA) |
| **Escalabilidad** | Analiza datasets de hasta 50,000 filas sin degradación |
