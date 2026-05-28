# UML-диаграмма компонентов

## Описание

Диаграмма показывает основные программные компоненты системы и их взаимодействие.

```mermaid
flowchart TD
    subgraph Client
        UI[Manager Web UI]
    end

    subgraph Backend
        API[Backend API]
        Auth[Auth Service]
        Rec[Recommendation Service]
    end

    subgraph ML
        Inference[Demand Forecast Inference]
        Training[Model Training Pipeline]
        Registry[Model Registry]
    end

    subgraph Data
        DWH[Data Warehouse]
        FS[Feature Store]
        Lake[Data Lake]
    end

    UI --> API
    API --> Auth
    API --> Rec
    Rec --> Inference
    Inference --> FS
    Inference --> Registry
    Training --> FS
    Training --> Registry
    Lake --> DWH
    DWH --> FS
    Rec --> DWH
```

## Назначение компонентов

- Manager Web UI — просмотр и принятие рекомендаций.
- Backend API — единая точка доступа для интерфейса.
- Recommendation Service — расчет объема заказа.
- Demand Forecast Inference — получение прогноза спроса.
- Model Training Pipeline — обучение ML-модели.
- Feature Store — хранение признаков.
- Model Registry — хранение версий моделей.
