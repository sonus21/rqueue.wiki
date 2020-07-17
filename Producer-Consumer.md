The Rqueue provides an abstraction over Redis for Producer and Consumer use case.
The library provides two types of queues to for producer/consumer. 
* General queue (FIFO)
* Delay queue (Priority queue)

Rqueue has been designed to handle different use cases and scenarios. 

Read More about Rqueue Design at [Introducing Rqueue: Redis Queue](https://medium.com/@sonus21/introducing-rqueue-redis-queue-d344f5c36e1b) 

Rqueue Architecture
--------------------
Rqueue Broker runs scheduled job as well as it communicates with Redis. 

```text
+-----------------------+                         +------------------------+
|                       |                         |                        |
|     Application       |                         |        Application     | 
|                       |                         |                        |
|-----------------------|         +-----+         |------------------------|
|       Rqueue          |    +--->|Redis|<---+    |         Rqueue         |
| +----------------+    |    |    +-----+    |    |    +----------------+  |                    
| |Rqueue Scheduler|    |    |               |    |    |Rqueue Scheduler|  |
| |----------------|    |    |    +-----+    |    |    |----------------|  |
| |Rqueue Producer |<---+----+--->|Redis|<---+----+--->|Rqueue Producer |  |
| |----------------|    |    |    +-----+    |    |    |----------------|  |
| | Rqueue Consumer|    |    |               |    |    |Rqueue Consumer |  |
| +----------------+    |    |    +-----+    |    |    +----------------+  |                
+-----------------------+    +--->|Redis|<---+    +------------------------+
                                  +-----+                                 
```  

Rqueue can be used to run consumer and producer on two different machines,
where on one machine only producer(s) would be running while on another machine
only consumer(s) would be running. 


```text
+-----------------------+                         +------------------------+
|                       |                         |                        |
| Producer Application  |                         | Consumer Application   | 
|                       |                         |                        |
|-----------------------|         +-----+         |------------------------|
|       Rqueue          |    +--->|Redis|<---+    |         Rqueue         |
| +----------------+    |    |    +-----+    |    |    +----------------+  |                    
| |Rqueue Scheduler|    |    |    +-----+    |    |    |Rqueue Scheduler|  |
| |----------------+----+----+--->|Redis|<---+----+--->|----------------|  |
| |Rqueue Producer |    |    |    +-----+    |    |    |Rqueue Consumer |  |
| +----------------+    |    |    +-----+    |    |    +----------------+  |
+-----------------------+    +--->|Redis|<---+    +------------------------+
                                  +-----+                                 
```  

Rqueue can't be directly used to push message on a queue, to push a message the application must
register queues using `registerQueue` methods of `MessageSender` interface.

For example
```java
@Component
class AppMessageSender {
   @Autowirted RqueueMessageSender rqueueMessageSender;
   @PostConstruct
   public void init(){
      for(String queue: queues ) {
         String[] priorities = getPriority(queue);
         rqueueMessageSender.registerQueue(queue, priorities);
      }
   }

   private String[] getPriority(String queue){
    return new String[]{};
   }
} 
```
If you have configured a producer and consumer on two different machines then you can disable Rqueue scheduler on producer machine using
`rqueue.scheduler.enabled=false` once we turn off Rqueue scheduler on producer application. 

```text
+-----------------------+                         +------------------------+
|                       |                         |                        |
| Producer Application  |                         | Consumer Application   | 
|                       |         +-----+         |                        |
|-----------------------|    +--->|Redis|<---+    |------------------------|
|       Rqueue          |    |    +-----+    |    |         Rqueue         |
|                       |    |               |    |    +----------------+  |                    |
| +----------------+    |    |    +-----+    |    |    |Rqueue Scheduler|  |                    
| |Rqueue Producer |----+----+--->|Redis|<---+----+--->|----------------+  |
| +----------------+    |    |    +-----+    |    |    | Rqueue Consumer|  |
|                       |    |               |    |    +----------------+  |
|                       |    |    +-----+    |    |                        |
+-----------------------+    +--->|Redis|<---+    +------------------------+
                                  +-----+                                 
```  


### Rqueue Scheduler
Rqueue scheduler is very flexible, it can be customized on different parameters. Following are supported configurations.

* `rqueue.scheduler.enabled=true` By default, the scheduler would be running on all machines, though it's not required,
 since running scheduler on one machine should be sufficient, disable Rqueue scheduler using this flag. 
* `rqueue.scheduler.listener.shared=true` Rqueue scheduler communicated with Redis consumer Redis PUB/SUB. 
This communication allows Rqueue to handle the message where messages have not been moved from delayed/processing queue to original queue. 
Rqueue uses RedisMessageListenerContainer of Spring Redis data to handle the Redis PUB/SUB communication.
If you're using same Redis connection than the same RedisMessageListenerContainer container can be used shared for the Application and Rqueue code.
The sharing of  `RedisMessageListenerContainer` container is controlled using this flag.
If sharing is disabled than Rqueue would create a new container to communicate with Redis. 
* `rqueue.scheduler.redis.enabled=true` Event based message movement can be turned off using this setting.
* `rqueue.scheduler.auto.start=true` Rqueue scheduler also have thread pools, that handles the message. 
If you would like to use only event based message movement than set auto start as false.
* `rqueue.scheduler.delayed.message.thread.pool.size=5` There could be many delayed queues, in that case Rqueue has to move more messages from ZSET to LIST. 
In such cases, you can increase thread pool size, the number of threads used for message movement is minimum of queue count and pool size.
* `rqueue.scheduler.processing.message.thread.pool.size=1` there could be some dead message in processing queue as well, if you're seeing large number of dead messages in processing queue,
 then you should increase the thread pool size. Processing queue is used for at least once message delivery guarantee.  
* `rqueue.scheduler.delayed.message.time.interval=5000` At what interval message should be moved from delayed queue to normal queue. 
The default value is 5 seconds, that means, you can observe minimum delay of 5 seconds in delayed message consumption.   

  
Message Headers
---------------
Rqueue exposed few message headers that can be used for tracing or some other purpose. 
* Message ID `@Header(RqueueMessageHeaders.ID) String messageId`
* Destination `@Header(RqueueMessageHeaders.DESTINATION) String queueName`
* Rqueue Message   `@Header(RqueueMessageHeaders.MESSAGE) RqueueMessage message`

```java
@Component
@Slf4j
public class MessageListener {
  @RqueueListener(value = "push-notification-queue",numRetries="3", 
    deadLetterQueue="failed-notification-queue")
  public void onMessage(Notification notification, @Header(RqueueMessageHeaders.ID) String messageId) {
    log.info("Push notification: {} {}", notification, messageId);
  }
}
```


Message Processor/Callback
---------------------------
Rqueue supports following message processors. Message processors can be used for different purpose, some use case could be setting up tracer, creating transaction etc. 
#### Pre Execution Processor
 This message processor is called before calling the handler methods, if the method returns `false` then message handler won't be called.

```java
class RqueueConfiguration{
  private MessageProcessor preExecutorMessageProcessor(){
    // return message processor object
  }

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
      SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
       MessageProcessor preExecutorMessageProcessor = preExecutorMessageProcessor();
     factory.setPreExecutionMessageProcessor(preExecutorMessageProcessor);
    return factory;
  } 
}
```

#### Discard Execution Processor
This message processor would be called whenever a message is discarded due to retry limit exceed.

```java
class RqueueConfiguration{
  private MessageProcessor discardMessageProcessor(){
    // return message processor object
  }

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
      SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
       MessageProcessor discardMessageProcessor = discardMessageProcessor();
     factory.setDiscardMessageProcessor(discardMessageProcessor);
    return factory;
  } 
}
```

#### Dead Letter Queue Processor
This message processor would be called whenever a message is moved to dead letter queue.
```java
class RqueueConfiguration{
  private MessageProcessor deadLetterQueueMessageProcessor(){
    // return message processor object
  }
  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
      SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
       MessageProcessor deadLetterQueueMessageProcessor = deadLetterQueueMessageProcessor();
     factory.setDeadLetterQueueMessageProcessor(deadLetterQueueMessageProcessor);
    return factory;
  } 
}
```
#### Manual Deletion Processor

This message processor would be called whenever a message is deleted manually.
```java
class RqueueConfiguration{
  private MessageProcessor manualDeletionMessageProcessor(){
    // return message processor object
  }

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
      SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
       MessageProcessor manualDeletionMessageProcessor = manualDeletionMessageProcessor();
     factory.setManualDeletionMessageProcessor(manualDeletionMessageProcessor);
    return factory;
  } 
}
```
#### Post Execution Processor
This message processor is called post the execution of message handler.

```java
class RqueueConfiguration{
  
  private MessageProcessor postExecutionMessageProcessor(){
    // return message processor object
  }

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
      SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
       MessageProcessor postExecutionMessageProcessor = postExecutionMessageProcessor();
     factory.setPostExecutionMessageProcessor(postExecutionMessageProcessor);
    return factory;
  } 
}
```


##  Message Deduplication
There are some times when you want to schedule unique messages on a queue. In such cases the older message needs to be discarded and new one should be consumed.
We can implement such use case using different mechanisms. Even before we implement this we need to see what makes a message unique, is that just an `ID` field or a composition of multiple fields.
Once you have identified what makes a message unique, we can use Pre execution message processor to discards older messages.

##### Enqueue Process

```java
interface MessageRepository {
  Long getLatestEnqueueAt(String messageId);
  void addEnqueueAt(String messageId, Long time);
}
class SimpleMessage{
   private String id;
}

class MessageSender {
   @Autowited MessageRepository messageRepository;
   @Autowired RqueueMessageSender rqueueMessageSender;
   public void sendMessage(SimpleMessage message){
      String id = message.getId();
      //TODO handle error case
      messageRepository.addEnqueueAt(id, System.currentTimeMillis());
      rqueueMessageSender.enqueueIn("simple-queue", message,  Duration.ofMinutes(10));
   }
}
```

UniqueMessageProcessor that implements MessageProcessor and returns false for the older messages.

```java
class UniqueMessageProcessor implements MessageProcessor{
  @Autowired MessageRepository messageRepository;
  @Override 
  boolean process(Object message, RqueueMessage rqueueMessage){
     if(message instanceof SimpleMessage){
       // here you can get id using composite fields, add a method to find the unique id
      String messageId = ((SimpleMessage)message).getId();
      Long latestEnqueueTime= messageRepository.getLatestEnqueueAt(messageId) ;
      // no entry return true
      // no new message return true
      return latestEnqueueTime==null || latestEnqueueTime<=rqueueMessage.getQueuedTime();
    }
   return true;
  }
}
```

Rqueue configuration, that uses preExecutionMessageProcessor to skip messages.

```java
class RqueueConfiguration{
  @Bean 
  public MessageProcessor preExecutionMessageProcessor(){
     return new UniqueMessageProcessor();
  }

  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
     SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory(); 
     MessageProcessor preExecutionMessageProcessor = preExecutionMessageProcessor();
     factory.setPreExecutionMessageProcessor(preExecutionMessageProcessor);
     return factory;
  } 
}
```

If your use case requires that older message should be executed while new one should be ignored than you can also implement that using
pre execution message processor.

```java
interface MessageRepository {
  Long getEnqueueAt(String messageId);
  void saveEnqueueAt(String messageId, Long time);
}

class MessageSender {
   @Autowired RqueueMessageSender rqueueMessageSender;
   public void sendMessage(SimpleMessage message){
      rqueueMessageSender.enqueueIn("simple-queue", message,  Duration.ofMinutes(10));
   }
}
```

```java
class UniqueMessageProcessor implements MessageProcessor{
  @Autowired MessageRepository messageRepository;
  @Override 
  boolean process(Object message, RqueueMessage rqueueMessage){
     if(message instanceof SimpleMessage){
      String messageId = ((SimpleMessage)message).getId();
      Long enqueueAt= messageRepository.getEnqueueAt(messageId) ;
      if( enqueueAt == null ){
        messageRepository.saveEnqueueAt(messageId, System.currentTimeMillis()) ;
        return  true;
      }
      // allow running the same message multiple times
      return enqueueAt==rqueueMessage.getQueuedTime();
    }
   return true;
  }
}
```

##### This does not handle the following cases
* Multiple similar messages enqueue at the same time.
* Multiple similar messages are trying to run at the same time.
* Enqueuing new message when the existing one is running.
* Enqueuing new message when the older message was discarded.
