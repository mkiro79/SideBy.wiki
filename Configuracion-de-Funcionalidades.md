# ⚙️ Configuración de Funcionalidades (Features)

Esta página describe las características que puedes activar o desactivar en el proyecto. La mayoría se controlan a través del archivo `.env` o mediante parámetros de configuración en el código.

---
## 🎨 Frontend Feature Flags

Frontend feature flags are managed in **[`apps/client/src/config/features.ts`](../solution-sideby/apps/client/src/config/features.ts)** and controlled via `VITE_FEATURE_*` environment variables.

### Active Feature Flags

| Flag Name | Env Variable | Default | Description | Location |
|-----------|--------------|---------|-------------|----------|
| **EMAIL_LOGIN** | `VITE_FEATURE_EMAIL_LOGIN` | `false` | Email/Password login (alternative to Google OAuth) | Entire auth system |
| **AI_ENABLED** | `VITE_FEATURE_AI_ENABLED` | `false` | AI prompt analysis in dataset configuration | Dataset wizard (ConfigurationStep) |
| **DATASET_EDIT_ENABLED** | `VITE_FEATURE_DATASET_EDIT_ENABLED` | `true` | Edit dataset metadata (button & routing) | DatasetCard & DatasetDetail page |

### Future Feature Flags (Commented)

```typescript
// ADVANCED_FILTERS: import.meta.env.VITE_FEATURE_ADVANCED_FILTERS === 'true' || false,
// EXPORT_PDF: import.meta.env.VITE_FEATURE_EXPORT_PDF === 'true' || false,
```

## 🤖 Backend Feature Flags

### Insights LLM Configuration

| Variable | Default | Description | Location |
|----------|---------|-------------|----------|
| **INSIGHTS_LLM_ENABLED** | `false` | Enable/disable AI narrative generation | [insights.controller.ts](../solution-sideby/apps/api/src/modules/insights/presentation/insights.controller.ts) |
| **INSIGHTS_LLM_PROVIDER** | `ollama` | LLM provider (`ollama`, `openai`) | - |
| **INSIGHTS_LLM_BASE_URL** | `http://localhost:11434/v1` | LLM endpoint URL | - |
| **INSIGHTS_LLM_MODEL** | `gemma2:9b` | Model name (alt: `qwen2.5:7b-instruct`) | - |
| **INSIGHTS_LLM_API_KEY** | `ollama` | API key/authentication | - |
| **INSIGHTS_LLM_TIMEOUT_MS** | `120000` | Request timeout in milliseconds. It's an async operation | - |
| **INSIGHTS_LLM_PROMPT_VERSION** | `v1` | Prompt template version | [insights.controller.ts](../solution-sideby/apps/api/src/modules/insights/presentation/insights.controller.ts) |

### Insights Caching
```dotenv
INSIGHTS_SUMMARY_CACHE_TTL_SECONDS=86400  # 24 hours
```
- Time-to-live for cached insights summaries
- Used in: [InsightCacheSchema.ts](../solution-sideby/apps/api/src/modules/insights/infrastructure/mongoose/InsightCacheSchema.ts)

### Dataset Constraints
```
DATASET_MAX_ROWS=50000  # Configurable via process.env
MAX_AI_CONTEXT_LENGTH=500  # Characters
MAX_AI_ANALYSIS_LENGTH=5000  # Characters
```
- Hardcoded in: [validation.rules.ts](../solution-sideby/apps/api/src/modules/datasets/domain/validation.rules.ts)


## 🎛️ How to Enable/Disable Features

### Frontend (React + Vite)

**1. Local Development**

Update **`solution-sideby/apps/client/.env.local`**:

```bash
# Enable AI features
VITE_FEATURE_AI_ENABLED=true

# Enable email login _(underconstruction)_
VITE_FEATURE_EMAIL_LOGIN=false

# Keep dataset editing disabled
VITE_FEATURE_DATASET_EDIT_ENABLED=false
```

**2. Backend Runtime Flags**

Update **`solution-sideby/apps/api/.env`**:

```bash
# Enable LLM insights
INSIGHTS_LLM_ENABLED=true

# Configure LLM provider
INSIGHTS_LLM_PROVIDER=ollama
INSIGHTS_LLM_BASE_URL=http://localhost:11434/v1
INSIGHTS_LLM_MODEL=gemma2:9b