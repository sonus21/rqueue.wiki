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

---

### Task store/Redis Connection

All tasks are stored in Redis database. As an application developer, you have the flexibility to specify the redis connection to be used by Rqueue. 
You need to specify redis connection via container factory's method `setRedisConnectionFactory`.
    
    
```java
class RqueueConfiguration {
  @Bean
  public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
    SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
    // StandAlone redis can use Jedis connection factory but for clustered redis, it's required to use Lettuce
    // because EVALSHA will not work with Jedis.
    
     // Stand alone redis configuration, Set fields of redis configuration
     RedisStandaloneConfiguration redisConfiguration = new RedisStandaloneConfiguration();
     
     // Redis cluster, set required fields
     RedisClusterConfiguration redisConfiguration = new RedisClusterConfiguration();
   
     // Create lettuce connection factory
     LettuceConnectionFactory redisConnectionFactory = new LettuceConnectionFactory(redisConfiguration);
     redisConnectionFactory.afterPropertiesset();
     factory.setRedisConnectionFactory(redisConnectionFactory);
     return factory;
  }
}
``` 

---

### Redis connection failure and retry  
Whenever a call to Redis failed then it would be retried in 5 seconds,  to change that we can set back off to some different value. 

```java
class RqueueConfiguration {
    @Bean
    public SimpleRqueueListenerContainerFactory simpleRqueueListenerContainerFactory(){
        SimpleRqueueListenerContainerFactory factory = new SimpleRqueueListenerContainerFactory();
        //...
        // set back off time to 100 milli second
        factory.setBackOffTime( 100 );
        return factory;
    }
}
```

### Task executor/Queue Concurrency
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

---

### Manual/Auto start of the container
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

---

### Message converters configuration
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
