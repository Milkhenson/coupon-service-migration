# Модель данных PostgreSQL - словарь и ER-диаграмма

Документ описывает целевую структуру БД для сервиса купонов на PostgreSQL. Определяет состав таблиц, типы данных, ключи, стратегию партиционирования и правила маппинга из Oracle. Служит основой для DDL-скриптов и контрактов API.

## 1. Словарь данных

### 1.1. STORE - справочник торговых точек

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| store_code | varchar(10) | Да | PK | Код торговой точки | Новая таблица (загружается из корпоративного справочника) |
| store_name | varchar(255) | Нет | | Название торговой точки | - |
| region | varchar(100) | Нет | | Регион | - |
| timezone | varchar(50) | Нет | | Часовой пояс ТТ | - |

*Примечание: справочник ТТ загружается из корпоративного источника (открытый вопрос О-21). Служит для проверки существования ТТ и ссылочной целостности.*

### 1.2. COUPON - купоны

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| coupon_num | varchar(20) | Да | PK (составной) | Номер купона | VARCHAR2(20) -> varchar(20) |
| promo_id | bigint | Да | FK -> PROMO | Акция активации | NUMBER(10) -> bigint |
| redemption_promo_id | bigint | Нет | FK -> PROMO | Акция гашения (заполняется при гашении) | Новое поле |
| status | char(1) | Да | | A (активен), D (погашен), E (ошибка) | CHAR(1) -> char(1) |
| activation_date | timestamptz | Да | PK (партиц.) | Дата и время активации | DATE -> timestamptz |
| redemption_date | timestamptz | Нет | | Дата и время гашения | DATE -> timestamptz |

**Партиционирование:** RANGE по `activation_date`.  
**Первичный ключ:** `(coupon_num, activation_date)` - ключ партиционирования должен входить в PK.

### 1.3. COUPON_EVENT - события по купонам

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| event_id | bigint | Да | PK (составной) | ID события (генерируется) | NUMBER(19) -> bigint |
| event_date | timestamptz | Да | PK (партиц.) | Дата и время события | DATE -> timestamptz |
| coupon_num | varchar(20) | Да | FK -> COUPON | Номер купона | VARCHAR2(20) -> varchar(20) |
| event_type | varchar(20) | Да | | ACTIVATE, REDEEM, RESTORE, ERROR_RESOLVE | VARCHAR2(10) -> varchar(20) (расширено) |
| promo_id | bigint | Да | FK -> PROMO | Акция операции | NUMBER(10) -> bigint |
| store_code | varchar(10) | Нет | FK -> STORE | Код ТТ; NULL для ручной операции | VARCHAR2(10) -> varchar(10) |
| pos_num | int | Нет | | Номер кассы; NULL для ручной | NUMBER(5) -> int |
| is_success | boolean | Да | | true (успешно), false (ошибка) | CHAR(1) -> boolean (Y/N -> true/false) |
| error_desc | varchar(4000) | Нет | | Описание ошибки (при is_success = false) | VARCHAR2(4000) -> varchar(4000) |

**Партиционирование:** RANGE по `event_date`.  
**Первичный ключ:** `(event_id, event_date)`.

### 1.4. PROMO - описание акций

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| promo_id | bigint | Да | PK | Номер акции | NUMBER(10) -> bigint |
| promo_guid | uuid | Да | UK | Код акции (GUID) | RAW(16) -> uuid |
| created_date | timestamptz | Да | | Дата создания акции | DATE -> timestamptz |
| description | varchar(1000) | Нет | | Описание акции | VARCHAR2(1000) -> varchar(1000) |
| load_date | timestamptz | Да | | Когда акция пришла | DATE -> timestamptz |

### 1.5. PROMO_STORE - акции по ТТ и датам

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| promo_id | bigint | Да | PK, FK -> PROMO | Номер акции | NUMBER(10) -> bigint |
| store_code | varchar(10) | Да | PK, FK -> STORE | Код торговой точки | VARCHAR2(10) -> varchar(10) |
| date_from | date | Да | PK | Дата начала действия | DATE -> date |
| date_to | date | Да | | Дата окончания действия | DATE -> date |

### 1.6. POS_KEY - ключи касс

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание | Маппинг из Oracle |
|---|---|---|---|---|---|
| store_code | varchar(10) | Да | PK, FK -> STORE | Код торговой точки | VARCHAR2(10) -> varchar(10) |
| pos_num | int | Да | PK | Номер кассы | NUMBER(5) -> int |
| valid_from | date | Да | PK | Дата начала действия | DATE -> date |
| secret_key_hash | varchar(128) | Да | | Хеш ключа безопасности | VARCHAR2(128) -> varchar(128) |
| valid_to | date | Нет | | Дата окончания действия | DATE -> date |

*Примечание: при ротации ключей на одну кассу создаётся несколько записей - текущий и следующий ключ - с разными VALID_FROM/VALID_TO.*

### 1.7. MANUAL_OPERATION_TASK - задачи массовых операций

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание |
|---|---|---|---|---|
| task_id | uuid | Да | PK | Идентификатор задачи |
| operation_type | varchar(20) | Да | | ACTIVATE, REDEEM, RESTORE |
| initiator | varchar(100) | Да | | Логин инициатора (кто запустил) |
| total_count | int | Да | | Общее количество купонов в загрузке |
| processed_count | int | Да | | Обработано (прогресс) |
| status | varchar(30) | Да | | in_queue, running, completed_success, completed_error |
| created_at | timestamptz | Да | | Дата и время постановки в очередь |
| completed_at | timestamptz | Нет | | Дата и время завершения |

*Примечание: результат операции (успешно/неуспешно по каждому купону) хранится в MANUAL_OPERATION_ITEM. Технические статусы соответствуют бизнес-статусам "в очереди / выполняется / завершена успешно / завершена с ошибкой" из ФТ-6.*

### 1.8. MANUAL_OPERATION_ITEM - купоны операции

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание |
|---|---|---|---|---|
| task_id | uuid | Да | PK, FK -> MANUAL_OPERATION_TASK | Идентификатор задачи |
| coupon_num | varchar(20) | Да | PK, FK -> COUPON | Номер купона |
| status | varchar(20) | Да | | success, error |
| error_reason | varchar(500) | Нет | | Причина ошибки (при status = error) |
| processed_at | timestamptz | Да | | Дата и время обработки купона |

*Примечание: many-to-many между задачами и купонами. Отчёт по задаче строится по этой таблице - пагинация, фильтр по статусу, поиск купона.*

### 1.9. IDEMPOTENCY_KEY - ключи идемпотентности

| Поле | Тип PostgreSQL | Обязательное | Ключ | Описание |
|---|---|---|---|---|
| idempotency_key | varchar(64) | Да | PK | Уникальный ключ операции от кассы |
| coupon_num | varchar(20) | Да | FK -> COUPON | Номер купона |
| operation_type | varchar(20) | Да | | Тип операции (активация/гашение) |
| result_code | varchar(20) | Да | | Код результата первого запроса |
| created_at | timestamptz | Да | | Время создания (для TTL/очистки) |

*Примечание: хранится в БД, чтобы ключ и изменение статуса купона были в одной транзакции. Это решение зафиксировано.*


## 2. ER-диаграмма

```mermaid
erDiagram
    STORE ||--o{ POS_KEY : "store_code"
    STORE ||--o{ PROMO_STORE : "store_code"
    STORE ||--o{ COUPON_EVENT : "store_code"
    PROMO ||--o{ COUPON : "promo_id"
    PROMO ||--o{ COUPON : "redemption_promo_id"
    PROMO ||--o{ COUPON_EVENT : "promo_id"
    PROMO ||--o{ PROMO_STORE : "promo_id"
    COUPON ||--o{ COUPON_EVENT : "coupon_num"
    COUPON ||--o{ MANUAL_OPERATION_ITEM : "coupon_num"
    COUPON ||--o{ IDEMPOTENCY_KEY : "coupon_num"
    MANUAL_OPERATION_TASK ||--o{ MANUAL_OPERATION_ITEM : "task_id"

    STORE {
        varchar(10) store_code PK
        varchar(255) store_name
        varchar(100) region
        varchar(50) timezone
    }

    COUPON {
        varchar(20) coupon_num PK
        bigint promo_id FK
        bigint redemption_promo_id FK
        char(1) status
        timestamptz activation_date PK
        timestamptz redemption_date
    }

    COUPON_EVENT {
        bigint event_id PK
        timestamptz event_date PK
        varchar(20) coupon_num FK
        varchar(20) event_type
        bigint promo_id FK
        varchar(10) store_code FK
        int pos_num
        boolean is_success
        varchar(4000) error_desc
    }

    PROMO {
        bigint promo_id PK
        uuid promo_guid UK
        timestamptz created_date
        varchar(1000) description
        timestamptz load_date
    }

    PROMO_STORE {
        bigint promo_id PK, FK
        varchar(10) store_code PK, FK
        date date_from PK
        date date_to
    }

    POS_KEY {
        varchar(10) store_code PK, FK
        int pos_num PK
        date valid_from PK
        varchar(128) secret_key_hash
        date valid_to
    }

    MANUAL_OPERATION_TASK {
        uuid task_id PK
        varchar(20) operation_type
        varchar(100) initiator
        int total_count
        int processed_count
        varchar(30) status
        timestamptz created_at
        timestamptz completed_at
    }

    MANUAL_OPERATION_ITEM {
        uuid task_id PK, FK
        varchar(20) coupon_num PK, FK
        varchar(20) status
        varchar(500) error_reason
        timestamptz processed_at
    }

    IDEMPOTENCY_KEY {
        varchar(64) idempotency_key PK
        varchar(20) coupon_num FK
        varchar(20) operation_type
        varchar(20) result_code
        timestamptz created_at
    }
```
## История изменений

| Версия | Дата | Автор | Что изменено |
|---|---|---|---|
| v1.0 | 25.11.2026 | Миляева Елена | Первая версия словаря данных и ER-диаграммы. |
| v2.1 | 27.11.2026 | Миляева Елена | Добавлено примечание о соответствии технических статусов (MANUAL_OPERATION_TASK) бизнес-статусам из ФТ-6. Добавлена таблица истории изменений. |
| v2.2 | 22.12.2026 | Миляева Елена | Добавлена таблица STORE (справочник ТТ); добавлена MANUAL_OPERATION_ITEM; убран jsonb result_summary из MANUAL_OPERATION_TASK; добавлен initiator; добавлено redemption_promo_id в COUPON; IDEMPOTENCY_KEY привязана к COUPON (FK) и обосновано хранение в БД; timestamp(0) -> timestamptz; is_success char(1) -> boolean; все таблицы ER связаны. |