# Архитектура системы

## Описание

Система строится как распределенная ML-платформа. Она получает данные из нескольких источников, сохраняет их в хранилищах, обучает модель и предоставляет рекомендации через пользовательский интерфейс.

## Диаграмма архитектуры

```mermaid
flowchart LR
    POS[POS-система продаж] --> ETL[ETL/ELT Pipeline]
    ERP[ERP/WMS остатки и поставки] --> ETL
    PROMO[Промо-система] --> ETL
    MDM[Справочники товаров и магазинов] --> ETL

    ETL --> DL[Data Lake]
    DL --> DWH[Data Warehouse]
    DWH --> FS[Feature Store]

    FS --> TRAIN[ML Training Pipeline]
    TRAIN --> REG[Model Registry]
    REG --> INF[Inference Service]

    FS --> INF
    INF --> REC[Order Recommendation Service]
    REC --> API[Backend API]
    API --> UI[Web UI менеджера]

    UI --> FEEDBACK[Feedback / Manager Decisions]
    FEEDBACK --> DWH

    INF --> MON[Monitoring]
    API --> MON
    DWH --> MON
```

## Компоненты

| Компонент | Назначение |
|---|---|
| POS | Источник данных о продажах |
| ERP/WMS | Остатки, поставки, складские данные |
| Data Lake | Хранение сырых данных |
| Data Warehouse | Подготовленные аналитические витрины |
| Feature Store | Признаки для обучения и прогнозирования |
| ML Training Pipeline | Обучение и проверка модели |
| Model Registry | Версионирование моделей |
| Inference Service | Расчет прогноза спроса |
| Recommendation Service | Расчет рекомендуемого заказа |
| Web UI | Интерфейс менеджера |
| Monitoring | Контроль качества данных, модели и системы |
