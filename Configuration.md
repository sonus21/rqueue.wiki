Apart from the basic configuration, it can be customized heavily, like number of tasks it would be executing concurrently.
More and more configurations can be provided using `SimpleRqueueListenerContainerFactory` class.

```java
class RqueueConfiguration{
  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
    // return SimpleRqueueListenerContainerFactory object
  } 
}
```

## Task executor/Queue Concurrency
The number of task executors are twice of the number of queues.
A custom or shared task executor can be configured using factory's `setTaskExecutor` method,
we need to provide an implementation of `AsyncTaskExecutor` class. 
It's possible to provide queue concurrency using `RqueueListener` annotation's field `concurrency`.
The concurrency could be some positive number like 10, it could be in range as well 5-10. 
If queue concurrency is provided then each queue will use their own task executor to execute consumed tasks, otherwise a shared task executor is used to execute tasks.   

A global number of workers can be configured using  `setMaxNumWorkers` method.
                                                                    

```java
class RqueueConfiguration {
    @Bean
    public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
        SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
        //...
        factory.setMaxNumWorkers(10);
        return factory;
    }
}
```

```java
class RqueueConfiguration {
    @Bean
    public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
        SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
        //...
        ThreadPoolTaskExecutor threadPoolTaskExecutor = new ThreadPoolTaskExecutor();
        threadPoolTaskExecutor.setThreadNamePrefix( "taskExecutor" );
        threadPoolTaskExecutor.setCorePoolSize(10);
        threadPoolTaskExecutor.setMaxPoolSize(50);
        threadPoolTaskExecutor.setQueueCapacity(0);
        threadPoolTaskExecutor.afterPropertiesSet();
        factory.setTaskExecutor(threadPoolTaskExecutor);
        return factory;
    }
}
```


When a custom executor is provided, then you must set MaxNumWorkers correctly, otherwise thread pool might be over or under utilised.
Over utilization of thread pool is not possible, it will thread task rejection error, under utilization can be handled as

```
ThreadPoolTaskExecutor threadPoolTaskExecutor = new ThreadPoolTaskExecutor();
threadPoolTaskExecutor.setThreadNamePrefix( "ListenerExecutor" );
threadPoolTaskExecutor.setCorePoolSize(corePoolSize);
threadPoolTaskExecutor.setMaxPoolSize(maxPoolSize);
threadPoolTaskExecutor.setQueueCapacity(queueCapacity);
threadPoolTaskExecutor.afterPropertiesSet();
factory.setTaskExecutor(threadPoolTaskExecutor);
```
In this configuration there are three variables `corePoolSize`, `maxPoolSize` and `queueCapacity`.

`corePoolSize` signifies the lower limit of active threads.  
`maxPoolSize` signifies the upper limit of active threads.
`queueCapacity` signify even though we have `maxPoolSize` running threads we can have `queueCapacity` tasks waiting in the queue, that can be dequeue and executed by the existing thread as soon as the running threads complete the execution.

If you have N queues then you can set maximum number of workers as `(maxPoolSize + queueCapacity - N )`

Here N threads are provided for polling queues, this is not a correct number when `priority` is used.
 
The number of message pollers would be sum of the followings.

1. Number of unique priority groups.
2. Number of queues whose priority is provided as `"critical=5,high=2"`.
3. Number of queues without priority.

If you don't want to go into the maths, then you can set 

* queueCapacity >= number of queues
* maxPoolSize >= 2 * number of queues
* corePoolSize >= number of queues

NOTE: Whenever you set queue capacity to non-zero then it can create duplicate message problem, since the polled messages are just waiting to be executed, if visibilityTimeout expires than other message listener will pull the same message. 



## Manual/Auto start of the container
Whenever container is refreshed or application is started then it is started automatically, it also comes with a graceful shutdown.
Automatic start of the container can be controlled using `autoStartup` flag, when autoStartup is false then application must call start and stop methods of container.
For further graceful shutdown application should call destroy method as well.

```java
class RqueueConfiguration {
    @Bean
    public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
        SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
        //...
        factory.setAutoStartup(false);
        return factory;
    }
}
```

```java
public class BootstrapController {
  @Autowired private RqueueMessageListenerContainer rqueueMessageListenerContainer;
  // ...
  public void start(){
    // ...
    rqueueMessageListenerContainer.start();
  }
   public void stop(){
    // ...
    rqueueMessageListenerContainer.stop();
  }
   public void destroy(){
    // ...
    rqueueMessageListenerContainer.destroy();
  }
  //...
}
```

## Message converters configuration
Generally any message can be converted to and from without any problems, though it can be customized by providing an implementation `org.springframework.messaging.converter.MessageConverter`, this message converter must implement both the methods of `MessageConverter` interface.
Implementation must make sure the return type of method `toMessage` is `Message<String>` while as in the case of `fromMessage` a object can be returned as well.


```java
class RqueueConfiguration { 
    @Bean
    public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
        SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
        //...
        MessageConverter messageConverter = new SomeFancyMessageConverter();
        List<MessageConverter> messageConverters = new ArrayList<>();
        messageConverters.add(messageConverter);
        factory.setMessageConverters(messageConverters);
        return factory;
    }
}
```
   
More than one message converter can be used as well, when more than one message converters are provided then they are used in the order, whichever returns **non null** value is used.


## Additional Configuration

* `rqueue.retry.per.poll` : The number of times, a polled message should be tried before declaring it dead or putting it back in the simple queue. The default value is `1`, that means a message would be executed only once and next execution will happen on next poll.
 While if we increase this to `N` then the polled message would be tries consecutively N times before it will be made available for other listeners.
* `rqueue.add.default.queue.with.queue.level.priority`:  This flags controls whether the default queue should be added in the listeners where priority has been defined like `priority="critical=5,high=3"`, if we add then the such queues will have one additional level that would be the default one, the default value is `true`. 
* `rqueue.default.queue.with.queue.level.priority`:  The priority of the default queue, when `rqueue.add.default.queue.with.queue.level.priority` is true, by default queue is placed in the middle.

