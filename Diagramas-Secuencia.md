# 🔄 Flujo de Generación de Insights

A continuación se detalla la secuencia lógica para la obtención de análisis automáticos:

```mermaid
sequenceDiagram
  autonumber
  participant FE as Frontend
  participant API as SideBy API
  participant UC as Insights Use Case
  participant DS as Dataset Repo
  participant GEN as Rule Engine / LLM
  participant CACHE as Cache

  FE->>API: GET /api/v1/datasets/{id}/insights
  API->>API: Validar JWT + rate limit
  API->>UC: execute(datasetId, userId, filters, forceRefresh)
  UC->>DS: Buscar dataset del usuario
  DS-->>UC: dataset

  alt cache válido y sin forceRefresh
    UC->>CACHE: leer
    CACHE-->>UC: insights
  else generar insights
    UC->>GEN: generar (rule-engine o ai-model)
    GEN-->>UC: insights
    UC->>CACHE: guardar (TTL)
  end

  UC-->>API: insights + meta
  API-->>FE: 200 OK