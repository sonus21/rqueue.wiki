<div>
   <img  align="left" src="https://raw.githubusercontent.com/sonus21/rqueue/master/rqueue-core/src/main/resources/public/rqueue/img/android-chrome-192x192.png" alt="Rqueue Logo" width="40">
   <h1 style="float:left">Rqueue</h1>
</div>

Rqueue is an asynchronous task executor(worker) built for spring framework based on the spring
framework's messaging library backed by Redis. It can be used as message broker as well, where all
services code is in Spring/Spring Boot. It supports Spring and Spring Boot framework.

## Features

* **Instant delivery** : Instant execute this message
* **Message scheduling** : A message can be scheduled for any arbitrary period
* **Unique message** : Unique message processing for a queue based on the message id
* **Periodic message** : Process same message at certain interval
* **Priority tasks** : task having some special priority like high, low, medium
* **Message delivery** : It's guaranteed that a message is consumed **at least once**.  (Message
  would be consumed by a worker more than once due to the failure in the underlying
  worker/restart-process etc, otherwise exactly one delivery)
* **Message retry** : Message would be retried automatically on application crash/failure/restart
  etc.
* **Automatic message serialization and deserialization**
* **Message Multicasting** : Call multiple message listeners on every message
* **Metrics** : In flight messages, waiting for consumption and delayed messages
* **Competing Consumers** : multiple messages can be consumed in parallel by different
  workers/listeners.
* **Concurrency** : Concurrency of any listener can be configured
* **Queue Priority** :
    * Group level queue priority(weighted and strict)
    * Sub queue priority(weighted and strict)
* **Long execution job** : Long running jobs can check in periodically.
* **Execution Backoff** : Exponential and fixed back off (default fixed back off)
* **Middleware** :  Add one or more middleware, middlewares are called before listener method.
* **Callbacks** : Callbacks for dead letter queue, discard etc
* **Events** : 1. Bootstrap event 2. Task execution event.
* **Redis connection** : A different redis setup can be used for Rqueue
* **Redis cluster** : Redis cluster can be used with Lettuce client.
* **Redis Sentinel** : Redis sentinel can be used with Rqueue.
* **Reactive Programming** : Supports reactive Redis and spring webflux
* **Web Dashboard** :  Web dashboard to manage a queue and queue insights including latency

#### NOTE: For Redis cluster, it's required to provide Lettuce client and MASTER [connection](https://github.com/sonus21/rqueue/issues/19)

## Configuration

### Spring-boot

* Get the latest one
  from [Maven central](https://search.maven.org/search?q=g:com.github.sonus21%20AND%20a:rqueue-spring-boot-starter)
* Add dependency
    * Gradle
    ```groovy
        implementation 'com.github.sonus21:rqueue-spring-boot-starter:2.7.0-RELEASE'
    ```
    * Maven
    ```xml
     <dependency>
        <groupId>com.github.sonus21</groupId>
        <artifactId>rqueue-spring-boot-starter</artifactId>
        <version>2.7.0-RELEASE</version>
    </dependency>
    ```

---

### Spring framework

* Get the latest one
  from [Maven central](https://search.maven.org/search?q=g:com.github.sonus21%20AND%20a:rqueue-spring)
* Add Dependency
    * Gradle
    ```groovy
        implementation 'com.github.sonus21:rqueue-spring:2.7.0-RELEASE'
    ```
    * Maven
    ```xml
     <dependency>
       <groupId>com.github.sonus21</groupId>
       <artifactId>rqueue-spring</artifactId>
       <version>2.7.0-RELEASE</version>
     </dependency>
    ```

2. Add annotation `EnableRqueue` on application config class
3. Provide a RedisConnectionFactory bean

```java

@EnableRqueue
public class Application {

  @Bean
  public RedisConnectionFactory redisConnectionFactory() {
    // return a redis connection factory
  }
}

```

## Message publishing/Task submission

Rqueue supports two types of tasks.

1. Instant tasks: execute tasks as soon as possible
2. Scheduled tasks: task that would be scheduled at given time or run in 5 minutes
3. Periodic tasks: run the same at a certain interval
4. Unique tasks: run unique jobs
5. Priority tasks: task having some special priority like high, low, medium

All messages need to be sent using `RqueueMessageEnqueuer` bean's `enqueueXXX`, `enqueueInXXX`
and `enqueueAtXXX` methods. It has handful number of `enqueue`, `enqueueIn`, `enqueueAt` methods, we
can use any of these methods based on the use case.

```java
public class MessageService {

  @AutoWired
  private RqueueMessageEnqueuer rqueueMessageEnqueuer;

  public void doSomething() {
    rqueueMessageEnqueuer.enqueue("simple-queue", "Rqueue is configured");
  }

  public void createJOB(Job job) {
    rqueueMessageEnqueuer.enqueue("job-queue", job);
  }

  // send notification in 30 seconds
  public void sendNotification(Notification notification) {
    rqueueMessageEnqueuer.enqueueIn("notification-queue", notification, 30 * 1000L);
  }

  // send notification every 60 seconds
  public void sendEveryMinuteNotification(Notification notification) {
    rqueueMessageEnqueuer.enqueuePeriodic("notification-queue", notification, 60 * 1000L);
  }

  //  update payment status uniquely
  public void updatePaymentStatus(PaymentRequest paymentRequest) {
    // unique id is  referenceId
    rqueueMessageEnqueuer
        .enqueueUnique("payment-update-queue", paymentRequest.getReferenceId(), paymentRequest);
  }

  // enqueue At example
  public void createInvoice(Invoice invoice, Instant instant) {
    rqueueMessageEnqueuer.enqueueAt("invoice-queue", invoice, instant);
  }

  // enqueue with priority, when sub queues are used as explained in the queue priority section.
  enum SmsPriority {
    CRITICAL("critical"),
    HIGH("high"),
    MEDIUM("medium"),
    LOW("low");
    private String value;
  }

  public void sendSms(Sms sms, SmsPriority priority) {
    rqueueMessageEnqueuer.enqueueWithPriority("sms-queue", priority.value(), sms);
  }
}
```

## Worker/Consumer/Task executor/Listener

Any method that's part of **spring bean**, can be marked as worker/message listener
using `RqueueListener` annotation

**Task execution policy:**

1. By default, all tasks would be retried for `Integer.MAX_VALUE` number of times, queue having dead
   letter queue set would be retried for `3` times, if retry count is not provided.
2. If we do not need any retry then we need to set retry count to zero
3. After retrying/executing a task N (>=1) times if we can't execute the given task then the task
   can be discarded or push to dead-letter-queue

```java

@Component
@Slf4j
public class MessageListener {

  @RqueueListener(value = "simple-queue")
  public void simpleMessage(String message) {
    log.info("simple-queue: {}", message);
  }

  @RqueueListener(value = "job-queue", numRetries = "3",
      deadLetterQueue = "failed-job-queue", concurrency = "5-10")
  public void onMessage(Job job) {
    log.info("Job alert: {}", job);
  }

  @RqueueListener(value = "push-notification-queue", numRetries = "3",
      deadLetterQueue = "failed-notification-queue")
  public void onMessage(Notification notification) {
    log.info("Push notification: {}", notification);
  }

  @RqueueListener(value = "sms", priority = "critical=10,high=8,medium=4,low=1")
  public void onMessage(Sms sms) {
    log.info("Sms : {}", sms);
  }

  @RqueueListener(value = "chat-indexing", priority = "20", priorityGroup = "chat")
  public void onMessage(ChatIndexing chatIndexing) {
    log.info("ChatIndexing message: {}", chatIndexing);
  }

  @RqueueListener(value = "chat-indexing-daily", priority = "10", priorityGroup = "chat")
  public void onMessage(ChatIndexing chatIndexing) {
    log.info("ChatIndexing message: {}", chatIndexing);
  }

  @RqueueListener(value = "chat-indexing-weekly", priority = "5", priorityGroup = "chat")
  public void onMessage(ChatIndexing chatIndexing) {
    log.info("ChatIndexing message: {}", chatIndexing);
  }
}
```

**Key points:**

* A task would be retried without any further configuration
* Method arguments are handled automatically, as in above example even task of `Job` type can be
  executed by workers.

Message Headers
---------------
Rqueue exposed few message headers that can be used for tracing or other purpose.

* Message ID `@Header(RqueueMessageHeaders.ID) String messageId`
* Destination `@Header(RqueueMessageHeaders.DESTINATION) String queueName`
* Rqueue Message   `@Header(RqueueMessageHeaders.MESSAGE) RqueueMessage message`

```java

@Component
@Slf4j
public class MessageListener {

  @RqueueListener(value = "push-notification-queue", numRetries = "3",
      deadLetterQueue = "failed-notification-queue")
  public void onMessage(Notification notification,
      @Header(RqueueMessageHeaders.ID) String messageId) {
    log.info("Push notification: {} {}", notification, messageId);
  }
}
```

## Reactive programming (Reactive Redis or Webflux)

Rqueue supports reactive programming for Spring Webflux and Reactive Redis. The Reactive feature
must be enabled using `rqueue.reactive.enabled=true`, by default this is disabled.

The only change is between the reactive app and non-reactive app is message enqueue process. The
application must autowire `ReactiveRqueueMessageEnqueuer` and each enqueue method call
returns `Mono<XYZ>` and this mono can be converted to blocking call. It can be combined with other
Mono/Flux to produce result.

## Migration from 1.x to 2.x

Set redis key **__rq::version=1** or add `rqueue.db.version=1` in the properties file, this is
required to handle data present in the old queues. It's safe to use version 2.x if existing queues
do not have any tasks to process. Look for the results of following redis commands.

```
1. LLEN <queueName> 
2. ZCARD rqueue-delay::<queueName>
3. ZCARD rqueue-processing::<queueName>
```

If all of these commands gives zero then all tasks have been consumed.
