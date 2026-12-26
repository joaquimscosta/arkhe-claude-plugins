# Event-Driven Module Communication

Event publishing, handling, and testing patterns for Spring Modulith.

## Table of Contents

- [Event Design](#event-design)
  - [Domain Event Structure](#domain-event-structure)
  - [Event Naming Conventions](#event-naming-conventions)
- [Event Publishing](#event-publishing)
  - [From Service](#from-service)
  - [From Aggregate (AbstractAggregateRoot)](#from-aggregate-abstractaggregateroot)
- [Event Handling](#event-handling)
  - [@ApplicationModuleListener](#applicationmodulelistener)
  - [Multiple Handlers](#multiple-handlers)
  - [Conditional Handling](#conditional-handling)
- [Event Externalization](#event-externalization)
  - [Mark Event for External Publication](#mark-event-for-external-publication)
  - [Configuration](#configuration)
  - [Custom Event Routing](#custom-event-routing)
- [Event Publication Log](#event-publication-log)
  - [Schema (Modulith 2.0+, PostgreSQL)](#schema-modulith-20-postgresql)
  - [Publication Lifecycle](#publication-lifecycle)
  - [When Completion Is Written (Modulith 2.2+)](#when-completion-is-written-modulith-22)
  - [Resubmitting Failed Publications](#resubmitting-failed-publications)
  - [Staleness Monitor (2.0+)](#staleness-monitor-20)
  - [Abandoning Publications (2.2+)](#abandoning-publications-22)
- [Testing with Scenario API](#testing-with-scenario-api)
  - [Basic Event Testing](#basic-event-testing)
  - [State Change Verification](#state-change-verification)
  - [Publishing Events Directly](#publishing-events-directly)
  - [Timeout Configuration](#timeout-configuration)
- [Error Handling](#error-handling)
  - [Handler Failure](#handler-failure)
  - [Dead Letter Handling](#dead-letter-handling)
- [Event Versioning](#event-versioning)
- [Best Practices](#best-practices)

## Event Design

### Domain Event Structure

```java
// Immutable record with all data handlers need
public record OrderSubmitted(
    Long orderId,
    CustomerId customerId,
    Money totalAmount,
    List<OrderLineDto> lines,
    Instant occurredAt
) {
    // Convenience constructor
    public OrderSubmitted(Long orderId, CustomerId customerId, Money totalAmount, List<OrderLineDto> lines) {
        this(orderId, customerId, totalAmount, lines, Instant.now());
    }
    
    // Nested DTO for aggregate data
    public record OrderLineDto(ProductId productId, int quantity, Money unitPrice) {}
}
```

```kotlin
data class OrderSubmitted(
    val orderId: Long,
    val customerId: CustomerId,
    val totalAmount: Money,
    val lines: List<OrderLineDto>,
    val occurredAt: Instant = Instant.now()
) {
    data class OrderLineDto(
        val productId: ProductId,
        val quantity: Int,
        val unitPrice: Money
    )
}
```

### Event Naming Conventions

- Past tense: `OrderSubmitted`, `PaymentProcessed`, `InventoryReserved`
- Include aggregate ID and relevant data
- Self-contained: handler shouldn't need to query back

## Event Publishing

### From Service

```java
@Service
@Transactional
public class OrderService {
    
    private final OrderRepository orders;
    private final ApplicationEventPublisher events;
    
    public Order submit(Long orderId) {
        Order order = orders.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));
        
        order.submit();
        Order saved = orders.save(order);
        
        // Publish after save
        events.publishEvent(new OrderSubmitted(
            saved.getId(),
            saved.getCustomerId(),
            saved.getTotal(),
            mapLines(saved.getLines())
        ));
        
        return saved;
    }
}
```

### From Aggregate (AbstractAggregateRoot)

```java
@Entity
public class Order extends AbstractAggregateRoot<Order> {
    
    public void submit() {
        if (status != OrderStatus.DRAFT) {
            throw new IllegalStateException("Cannot submit non-draft order");
        }
        this.status = OrderStatus.SUBMITTED;
        
        // Register event - published when repository.save() called
        registerEvent(new OrderSubmitted(this.id, this.customerId, this.total, mapLines()));
    }
}

// Service just saves - events published automatically
@Transactional
public Order submit(Long orderId) {
    Order order = orders.findById(orderId).orElseThrow();
    order.submit();
    return orders.save(order);  // Events dispatched here
}
```

## Event Handling

### @ApplicationModuleListener

Combines:
- `@Async` — Non-blocking
- `@Transactional(propagation = REQUIRES_NEW)` — New transaction
- `@TransactionalEventListener(phase = AFTER_COMMIT)` — After publisher commits

```java
@Component
public class InventoryEventHandler {
    
    private final StockRepository stocks;
    private final StockReservationService reservations;
    
    @ApplicationModuleListener
    void on(OrderSubmitted event) {
        // Runs after order transaction commits
        // In its own transaction
        // Async (non-blocking for caller)
        
        event.lines().forEach(line -> {
            stocks.decrementStock(line.productId(), line.quantity());
            reservations.create(event.orderId(), line.productId(), line.quantity());
        });
    }
    
    @ApplicationModuleListener
    void on(OrderCancelled event) {
        reservations.releaseForOrder(event.orderId());
    }
}
```

### Multiple Handlers

```java
// Notification module
@Component
public class NotificationEventHandler {
    
    @ApplicationModuleListener
    void sendConfirmation(OrderSubmitted event) {
        emailService.sendOrderConfirmation(event.customerId(), event.orderId());
    }
}

// Analytics module
@Component
public class AnalyticsEventHandler {
    
    @ApplicationModuleListener
    void trackOrder(OrderSubmitted event) {
        analytics.track("order_submitted", Map.of(
            "orderId", event.orderId(),
            "amount", event.totalAmount().amount()
        ));
    }
}
```

### Conditional Handling

```java
@ApplicationModuleListener
void on(OrderSubmitted event) {
    if (event.totalAmount().amount().compareTo(BigDecimal.valueOf(1000)) > 0) {
        // Only for high-value orders
        fraudDetection.analyze(event);
    }
}
```

## Event Externalization

### Mark Event for External Publication

```java
@Externalized("orders::#{#this.orderId}")
public record OrderSubmitted(Long orderId, CustomerId customerId, ...) {}
```

Routing key: `orders::123` (for Kafka/RabbitMQ partitioning)

### Configuration

```properties
# Enable externalization
spring.modulith.events.externalization.enabled=true

# Use JDBC event publication log (recommended)
spring.modulith.events.jdbc.enabled=true
spring.modulith.events.jdbc.schema-initialization.enabled=true

# Kafka
spring.modulith.events.kafka.enabled=true
spring.kafka.bootstrap-servers=localhost:9092

# RabbitMQ
spring.modulith.events.amqp.enabled=true
spring.rabbitmq.host=localhost
```

### Custom Event Routing

```java
@Configuration
public class EventExternalizationConfig {
    
    @Bean
    EventExternalizationConfiguration eventConfig() {
        return EventExternalizationConfiguration.externalizing()
            .select(annotatedAsExternalized())
            .mapping(OrderSubmitted.class, event -> new OrderDTO(
                event.orderId(),
                event.totalAmount().amount()
            ))
            .routeKey(OrderSubmitted.class, event -> 
                "orders." + event.customerId().value())
            .build();
    }
}
```

## Event Publication Log

Ensures at-least-once delivery with a JDBC-backed log. Entries are written in the original business transaction and tracked through a lifecycle.

### Schema (Modulith 2.0+, PostgreSQL)

Auto-created with `spring.modulith.events.jdbc.schema-initialization.enabled=true`. If you manage the schema with Flyway or Liquibase, copy the DDL for your database from the [Modulith appendix](https://docs.spring.io/spring-modulith/reference/appendix.html) rather than this excerpt.

```sql
CREATE TABLE IF NOT EXISTS event_publication
(
  id                     UUID NOT NULL,
  listener_id            TEXT NOT NULL,
  event_type             TEXT NOT NULL,
  serialized_event       TEXT NOT NULL,
  publication_date       TIMESTAMP WITH TIME ZONE NOT NULL,
  completion_date        TIMESTAMP WITH TIME ZONE,
  status                 TEXT,
  completion_attempts    INT,
  last_resubmission_date TIMESTAMP WITH TIME ZONE,
  PRIMARY KEY (id)
);
CREATE INDEX IF NOT EXISTS event_publication_serialized_event_hash_idx
  ON event_publication USING hash(serialized_event);
CREATE INDEX IF NOT EXISTS event_publication_by_completion_date_idx
  ON event_publication (completion_date);
```

`spring.modulith.events.completion-mode=archive` also needs `event_publication_archive`, with the same columns. Upgrading from 1.x: add the `status`, `completion_attempts` and `last_resubmission_date` columns in a migration before deploying.

### Publication Lifecycle

| Status | Meaning |
|--------|---------|
| `PUBLISHED` | Stored, waiting for a listener |
| `PROCESSING` | A listener claimed it and is running |
| `COMPLETED` | Listener succeeded (completion date set, unless `completion-mode=delete`) |
| `FAILED` | Listener threw, or the staleness monitor marked it stale |
| `RESUBMITTED` | A failed publication was resubmitted and is pending again |
| `ABANDONED` (2.2+) | Failed, and an `AbandonPolicy` decided it must never be resubmitted |

### When Completion Is Written (Modulith 2.2+)

```properties
# Default: mark complete right before the listener's transaction commits.
# Completion and the listener's own changes commit or roll back together.
spring.modulith.events.completion=in-listener

# Pre-2.2 behavior: complete in a separate transaction after the listener finishes.
# spring.modulith.events.completion=in-interceptor
```

Listeners that are not transactional, or run in a read-only transaction, keep the separate-transaction behavior either way. With `in-listener`, a listener that commits its work but then fails can no longer leave a "done but not marked complete" publication behind, so duplicate handling on resubmission becomes rarer (idempotent listeners are still recommended).

### Resubmitting Failed Publications

Use `FailedEventPublications` (2.0+) to retry only failed entries, and `IncompleteEventPublications` with `ResubmissionOptions` to retry anything not completed:

```java
@Component
class FailedEventResubmitter {

    private final FailedEventPublications failed;

    FailedEventResubmitter(FailedEventPublications failed) {
        this.failed = failed;
    }

    @Scheduled(fixedRate = 60_000)  // every minute
    void resubmitFailed() {
        failed.resubmit(ResubmissionOptions.defaults()
            .withBatchSize(50)
            .withMinAge(Duration.ofMinutes(5)));
    }
}
```

Resubmission moves a publication from `FAILED` to `RESUBMITTED` and updates `last_resubmission_date`.

### Staleness Monitor (2.0+)

Publications stuck in `PUBLISHED`, `PROCESSING` or `RESUBMITTED` (for example after a crash) are only marked `FAILED`, and so become resubmittable, if a staleness duration is set. All durations default to zero, which leaves the monitor off.

```properties
spring.modulith.events.staleness.check-interval=1m
spring.modulith.events.staleness.published=10m
spring.modulith.events.staleness.processing=10m
spring.modulith.events.staleness.resubmitted=10m
```

### Abandoning Publications (2.2+)

Stop retrying after a number of completion attempts:

```properties
# Default -1 = never abandon
spring.modulith.events.resubmission.abandon-after-attempts=5
```

Or decide per publication with one or more `AbandonPolicy` beans (consulted in `@Order`; the first `ABANDON` or `RETAIN` wins, `DEFAULT` falls through to the property):

```java
@Bean
AbandonPolicy abandonObsoleteEvents() {
    return publication -> publication.getEvent() instanceof LegacyOrderEvent
        ? AbandonPolicy.Decision.ABANDON
        : AbandonPolicy.Decision.DEFAULT;
}
```

The decision is made only when a listener invocation fails; publications already `FAILED` before you add a policy are not abandoned retroactively. `ABANDONED` entries are persisted following `completion-mode` (update, delete or archive).

## Testing with Scenario API

### Basic Event Testing

```java
@ApplicationModuleTest
class OrderModuleTest {
    
    @Autowired
    OrderService orders;
    
    @Test
    void orderSubmissionPublishesEvent(Scenario scenario) {
        // Given
        Long orderId = createTestOrder();
        
        // When/Then
        scenario.stimulate(() -> orders.submit(orderId))
            .andWaitForEventOfType(OrderSubmitted.class)
            .matching(event -> event.orderId().equals(orderId))
            .toArriveAndVerify(event -> {
                assertThat(event.totalAmount()).isNotNull();
                assertThat(event.lines()).isNotEmpty();
            });
    }
}
```

### State Change Verification

```java
@Test
void inventoryUpdatedOnOrderSubmission(Scenario scenario) {
    // Given
    ProductId productId = ProductId.generate();
    stockRepository.save(new Stock(productId, 100));
    Long orderId = createOrderWithProduct(productId, 5);
    
    // When/Then
    scenario.stimulate(() -> orders.submit(orderId))
        .andWaitForEventOfType(OrderSubmitted.class)
        .toArriveAndVerify(event -> {
            Stock stock = stockRepository.findByProductId(productId);
            assertThat(stock.getQuantity()).isEqualTo(95);
        });
}
```

### Publishing Events Directly

```java
@Test
void inventoryHandlesOrderSubmitted(Scenario scenario) {
    // Given
    ProductId productId = ProductId.generate();
    stockRepository.save(new Stock(productId, 100));
    
    // When - publish event directly
    OrderSubmitted event = new OrderSubmitted(
        1L,
        CustomerId.generate(),
        Money.of(100),
        List.of(new OrderLineDto(productId, 10, Money.of(10)))
    );
    
    // Then
    scenario.publish(event)
        .andWaitForStateChange(() -> stockRepository.findByProductId(productId))
        .andVerify(stock -> assertThat(stock.getQuantity()).isEqualTo(90));
}
```

### Timeout Configuration

```java
scenario.stimulate(() -> orders.submit(orderId))
    .andWaitForEventOfType(OrderSubmitted.class)
    .toArriveWithin(Duration.ofSeconds(5))
    .andVerify(event -> { ... });
```

## Error Handling

### Handler Failure

If a handler fails, the event publication log retains the event for reprocessing.

```java
@ApplicationModuleListener
void on(OrderSubmitted event) {
    try {
        inventoryService.reserve(event);
    } catch (InsufficientStockException e) {
        // Publish compensating event
        events.publishEvent(new InventoryReservationFailed(
            event.orderId(),
            e.getProductId(),
            e.getRequestedQuantity()
        ));
    }
}
```

### Dead Letter Handling

```java
@Configuration
public class EventConfig {
    
    @Bean
    EventPublicationRegistry eventPublicationRegistry(
            EventPublicationRepository repository
    ) {
        return new DefaultEventPublicationRegistry(repository) {
            @Override
            protected void onPublicationFailure(EventPublication publication, Throwable cause) {
                log.error("Event publication failed: {}", publication.getEvent(), cause);
                alerting.notify("Event processing failed", cause);
            }
        };
    }
}
```

## Event Versioning

For evolving event schemas:

```java
// V1
public record OrderSubmittedV1(Long orderId, BigDecimal amount) {}

// V2 - added customerId
public record OrderSubmitted(
    Long orderId,
    CustomerId customerId,
    BigDecimal amount
) {
    // Migration from V1
    public static OrderSubmitted fromV1(OrderSubmittedV1 v1, CustomerId customerId) {
        return new OrderSubmitted(v1.orderId(), customerId, v1.amount());
    }
}
```

## Best Practices

1. **Events are contracts** — Don't change structure without versioning
2. **Include all needed data** — Handlers shouldn't query back
3. **One handler per concern** — Separate inventory, notifications, analytics
4. **Idempotent handlers** — Events may be redelivered
5. **Test with Scenario API** — Verify event flow, not just publication
6. **Monitor publication log** — Alert on stuck events
