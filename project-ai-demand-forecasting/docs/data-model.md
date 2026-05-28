# Структура данных и ER-диаграмма

## Описание данных

Система использует распределенные источники данных:

- POS-система: чеки и продажи;
- ERP/WMS: остатки и поставки;
- MDM: справочники товаров и магазинов;
- промо-система: акции и скидки;
- ML-сервисы: прогнозы и рекомендации.

## Основные сущности

| Сущность | Описание |
|---|---|
| Store | Магазин |
| Product | Товар |
| Sale | Продажа |
| Inventory | Остаток товара |
| Promotion | Акция |
| DemandForecast | Прогноз спроса |
| OrderRecommendation | Рекомендация по заказу |
| ManagerDecision | Решение менеджера |

## ER-диаграмма

```mermaid
erDiagram
    STORE ||--o{ SALE : has
    PRODUCT ||--o{ SALE : sold_as
    STORE ||--o{ INVENTORY : contains
    PRODUCT ||--o{ INVENTORY : tracked_as
    PRODUCT ||--o{ PROMOTION : participates
    STORE ||--o{ DEMAND_FORECAST : receives
    PRODUCT ||--o{ DEMAND_FORECAST : forecasted_for
    DEMAND_FORECAST ||--|| ORDER_RECOMMENDATION : generates
    ORDER_RECOMMENDATION ||--o{ MANAGER_DECISION : reviewed_by

    STORE {
        int store_id PK
        string region
        string format
        float area
    }

    PRODUCT {
        int product_id PK
        string name
        string category
        string brand
        int shelf_life_days
        int package_size
    }

    SALE {
        int sale_id PK
        int store_id FK
        int product_id FK
        datetime sale_time
        int quantity
        float price
        float discount
    }

    INVENTORY {
        int inventory_id PK
        int store_id FK
        int product_id FK
        date date
        int stock_qty
    }

    PROMOTION {
        int promotion_id PK
        int product_id FK
        date start_date
        date end_date
        float discount_percent
    }

    DEMAND_FORECAST {
        int forecast_id PK
        int store_id FK
        int product_id FK
        date forecast_date
        int horizon_days
        float predicted_qty
        string model_version
    }

    ORDER_RECOMMENDATION {
        int recommendation_id PK
        int forecast_id FK
        int recommended_qty
        string explanation
        datetime created_at
    }

    MANAGER_DECISION {
        int decision_id PK
        int recommendation_id FK
        string status
        int final_qty
        string comment
    }
```

## Почему данные распределенные

Данные не находятся в одной базе. Продажи создаются в POS-системе, остатки — в ERP/WMS, справочники — в MDM, акции — в отдельной промо-системе. ML-система объединяет эти данные через ETL/ELT-процессы.
