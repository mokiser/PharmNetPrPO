# С4 — Code (C4 уровень 4, лекции 7–8)

Универсальной диаграммы уровня кода нет — под задачу выбирается
инструмент. Здесь: **диаграмма классов** (статическая структура ключевого контура продажи)
и **диаграмма последовательности** (как запрос проходит по слоям). Диаграмма состояний
партии — в `05-domain-model.md`. Стиль внутри
контейнеров — ADR-4 (гибрид: слоистые пакеты + гексагональные порты/адаптеры).

## 1. Статика: классы сквозь пакеты (лекция 8 — пакеты, интерфейсы, виды связей)

Пакеты задают физические границы: `domain` (чистые сущности и правила,
без фреймворков) → `application` (сервисы и порты-интерфейсы рядом с бизнес-логикой, DIP) →
`adapters` (контроллеры на входе, JPA/HTTPS на выходе). Зависимости — только внутрь, к домену.

```mermaid
%%{init: {"themeVariables": {"fontSize": "20px"}, "class": {"useMaxWidth": false}}}%%
classDiagram
    direction LR

    namespace domain {
        class Drug {
            +tradeName
            +dispensingCategory
            +categoryMarkup
            +requiresPrescription() bool
        }
        class Batch {
            +batchNumber
            +expiryDate
            +purchasePrice
            +status: BatchStatus
            +isDiscounted: bool = false
            +discountedPrice: decimal?
            +applyDiscount(price)
            +effectivePrice() decimal
        }
    }

    namespace application {
        class SaleService {
            +createSale(request)
        }
        class MarkingPort {
            <<interface>>
            +acceptMarkingCodes(codes)
            +registerDisposal(codes)
        }
        class PrescriptionPort {
            <<interface>>
            +verify(prescriptionNumber) Prescription
        }
        class BatchRepositoryPort {
            <<interface>>
            +findByFEFO(drug) Batch
            +save(batch)
        }
    }

    namespace adapters {
        class SalesController {
            +POST /sales
        }
        class SaleRequestDTO {
            <<DTO>>
            +drugCode
            +quantity
            +prescriptionNumber?
        }
        class BatchEntity {
            <<entity>>
            +id
            +expiryDate
            +isDiscounted
            +discountedPrice
        }
        class JpaBatchRepository {
            +findByFEFO(drug) Batch
        }
        class HttpsMarkingAdapter {
            +registerDisposal(codes)
        }
        class HttpsPrescriptionAdapter {
            +verify(prescriptionNumber) Prescription
        }
        class BatchMapper {
            +toDomain(entity) Batch
            +toEntity(batch) BatchEntity
        }
    }

    %% Aggregation (not composition!): a Drug in the catalogue exists without batches
    Drug "1" o-- "0..*" Batch : supplied in batches

    SaleService --> BatchRepositoryPort : depends on interface (DIP)
    SaleService --> MarkingPort : depends on interface (DIP)
    SaleService --> PrescriptionPort : depends on interface (DIP)
    SaleService ..> Batch : FEFO / price rules (temporary, not a field)

    JpaBatchRepository ..|> BatchRepositoryPort : implements
    HttpsMarkingAdapter ..|> MarkingPort : implements (HTTPS POST)
    HttpsPrescriptionAdapter ..|> PrescriptionPort : implements (HTTPS GET)
    SalesController --> SaleRequestDTO : receives as input
    SalesController --> SaleService : calls
    BatchMapper --> BatchEntity : maps at the boundary
    BatchMapper --> Batch : maps at the boundary
    JpaBatchRepository --> BatchMapper : uses
```

## 2. Динамика: последовательность рецептурной продажи

```mermaid
%%{init: {"themeVariables": {"fontSize": "16px"}, "sequence": {"useMaxWidth": false}}}%%
sequenceDiagram
    actor Pharmacist
    participant UI as SalesController
    participant Svc as SaleService
    participant Rx as PrescriptionPort / HttpsPrescriptionAdapter
    participant Repo as BatchRepositoryPort / JpaBatchRepository
    participant Mark as MarkingPort / HttpsMarkingAdapter
    participant DB as PostgreSQL

    Pharmacist->>UI: sale items + prescriptionNumber
    UI->>Svc: createSale(SaleRequestDTO)
    Svc->>Repo: findByFEFO(drug)
    Repo-->>Svc: Batch (in stock, not expired) or empty
    alt Only expired / out of stock
        Svc-->>UI: rejected - expired / out of stock (BR-1)
    end
    Svc->>Rx: verify(prescriptionNumber)
    alt Prescription service unavailable (5 s)
        Rx-->>Svc: error
        Svc-->>UI: rejected, fail-closed (BR-3, ADR-3)
    else Invalid prescription / limit exceeded
        Rx-->>Svc: status, limit
        Svc-->>UI: rejected with reason / dispensed up to limit only
    end
    Svc->>Svc: price = batch.effectivePrice() (discount via isDiscounted flag)
    Svc->>Repo: decrement quantity, save (transaction)
    Svc->>DB: sale + stock >= 0 + audit + marking outbox record
    Svc->>Mark: registerDisposal(codes) via HTTPS POST
    alt Marking system unavailable
        Mark-->>Svc: deferred
        Note over Svc,DB: marking record stays in outbox,<br/>HTTPS resend later (ADR-2)<br/>dispensing is not blocked (NFR-4)
    end
    Svc-->>UI: Sale completed
    UI-->>Pharmacist: receipt / rejection with reason
```

## 3. SOLID — чем границы удерживаются (лекция 8)

| Принцип                              | Где виден в «ФармаСеть»                                                                                                               | Что ломается без него                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **SRP** — одна причина изменения     | `SaleService`, `HttpsMarkingAdapter`, `BatchMapper` раздельно                                                                 | Формат ответа ЧЗ правит логику продажи                                                 |
| **OCP** — расширение без модификации | Новая интеграция = новый адаптер к существующему порту, `SaleService` не меняется                                                  | Каждый новый внешний сервис — переписывание сервисов                                   |
| **LSP** — заменимость подтипов       | Любой адаптер порта (`Https*`, тестовый in-memory) взаимозаменяем, контракт не ослаблен                                               | Тестовый адаптер «понимает» только счастливый путь                                     |
| **ISP** — узкие интерфейсы           | Отдельные `MarkingPort` и `PrescriptionPort` вместо одного «толстого» `IntegrationPort`                                                       | Клиент зависит от методов, которых не использует                                       |
| **DIP** — зависимость от абстракций  | Интерфейсы портов объявлены в `application`, реализации — в `adapters`; внедрение через конструктор, не `new Https...` внутри сервиса | Замена JPA/HTTPS-клиента переписывает бизнес-логику; домен нельзя тестировать без сети |
