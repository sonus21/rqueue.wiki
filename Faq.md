FAQs

#### Handle different type of messages by a single listener

----

There are times when you want to use the same message listener to execute different types of
asynchronous tasks. In such cases you can create a superclass and multiple subclass for this class,
in the listener you should use the superclass and subclass objects in enqueueing.

**Define Message Classes**

```java
class FancyMessage {

}

class SuperFancyMessage extends FancyMessage {

  private boolean fancy;
}

class OkOkFancyMessage extends FancyMessage {

  private boolean okOk;
}
```

`FancyMessage` is super class for `OkOkFancy` and `SuperFancyMessage`, now we can
enqueue  `OkOkFancyMessage` and `SuperFancyMessage` in the same queue.

**Enqueuing Process**

```java

@Component
class MyMessageEnqueuer {

  @Autowired
  private RqueueMessageEnqueuer rqueueMessageEnqueuer;

  public void enqueueFancyMessage(FancyMessage fancyMessage) {
    rqueueMessageEnqueuer.enqueue("fancy-queue", fancyMessage);
    // handle error
  }
}
```

**Message Listener**

```java

@Component
class FancyMessageListener {

  private void handleSuperFancyMessage(SuperFancyMessage superFancyMessage) {
    //TODO
  }

  private void handleOkOkFancyMessage(OkOkFancyMessage okOkFancyMessage) {
    //TODO
  }

  @RqueueListener("fancy-queue")
  public void handleMessage(FancyMessage fancyMessage) {
    if (fancyMessage instanceof SuperFancyMessage) {
      handleSuperFancyMessage((SuperFancyMessage) fancyMessage);
    } else if (fancyMessage instanceof OkOkFancyMessage) {
      handleOkOkFancyMessage((OkOkFancy) fancyMessage);
    } else {
      //TODO
    }
  }
}
```

#### How do we apply RateLimiting

----

Rate limiting can be only implemented using Middleware, in the middleware you can do whatever you
want, so in this case we can check whether the given message should be allowed or rejected.

```java
 class MyRateLimiter implements RateLimiterMiddleware {

  // Guava rate limiter, you can use any other rate limiter
  final RateLimiter rateLimiter;

  TestRateLimiter(RateLimiter rateLimiter) {
    this.rateLimiter = rateLimiter;
  }

  @Override
  public boolean isThrottled(Job job) {
    // here you can check queue and any other details for rate limiting
    RqueueMessage rqueueMessage = job.getRqueueMessage();
    // check for rate-limited-queue
    if (rqueueMessage.getQueueName().equals("rate-limited-queue")) {
      return rateLimiter.tryAcquire();
    }
    // checking message object type, rate limiting is enabled for RateLimitedMessage
    Object message = job.getMessage();
    if (message instanceof RateLimitedMessage) {
      return rateLimiter.tryAcquire();
    }
    return true;
  }
}
```

Using rate limiting middleware

```java
public class RqueueConfiguration {

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory() {
    SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
    RateLimiterMiddleware limiterMiddleware = new MyRateLimiter();
    factory.useMiddleware(limiterMiddleware);
    // add other middlewares here
    return factory;
  }
}
```

#### Generic Message

----

Rqueue does not support generic class.

#### Message are delayed in listener

Generally all scheduled/non-scheduled message should be consumed by a listener within 5 seconds (
polling interval/scheduled job polling interval). In some occasions there could be many messages in
the queue, and you don't have enough listeners to process those messages than delay could be large,
if you're observing high delay then you can increase concurrency of that queue. For scheduled
message you can also browse queue details web page, the time left should be always
greater > `-1000 (
1 second)`. Inspect Scheduled Queue Time left

* Head to http://localhost:8080/rqueue
* Click on queues
* Click on the required queue from list
* Click on Scheduled link, this will open a pop-up to display scheduled messages

If observe the value here is too high or so, in such cases you can set the value
of `rqueue.scheduler.delayed.message.thread.pool.size` to some higher value, by default it's
configured to use `3` threads.

#### Retrieve a job position in queue

A job can be either of three status

* Waiting for processing
* Waiting in scheduled state as scheduled time has not reached
* Being processed

Finding a job position is difficult since in some cases jobs are in Redis `LIST` and other case it's
in `ZSET`. We would have to do a sequential search to identify the job position, and some
calculation to arrive at the index, still it can be inaccurate since jobs are getting consumed in
parallel. We can do some approximation just like check size of pending messages queue etc.

```java
class TestJobPosition {

  @Autowired
  private RqueueQueueMetrics rqueueQueueMetrics;

  public long getTestQueueSize() {
    // not considering processing queue as they are currently being processed
    return rqueueQueueMetrics.getPendingMessageCount("test-queue") + rqueueQueueMetrics
        .getScheduledMessageCount("test-queue");
  }

}
```




