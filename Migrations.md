## 1.x to 2.x

Set redis key **__rq::version=1** or add `rqueue.db.version=1` in the properties file, this is
required to handle data present in the old queues. It's safe to use version 2.x if existing queues
do not have any tasks to process. Look for the results of following redis commands.

```
1. LLEN <queueName> 
2. ZCARD rqueue-delay::<queueName>
3. ZCARD rqueue-processing::<queueName>
```

If all of these commands gives zero then all tasks have been consumed.

## 2.9.0 to 2.10+

Some configuration keys have been renamed

* Monitoring key has been renamed to `scheduled.queue.size` from `delayed.queue.size`
* `rqueue.scheduler.delayed.message.thread.pool.size`
  to `rqueue.scheduler.scheduled.message.thread.pool.size`
* `rqueue.scheduler.delayed.message.time.interval`
  to `rqueue.scheduler.scheduled.message.time.interval`
* `rqueue.scheduled.queue.prefix` to `rqueue.delayed.queue.prefix`
* `rqueue.delayed.queue.channel.prefix` to `rqueue.scheduled.queue.channel.prefix`

If you do not use these configuration keys then you can directly migrate without doing anything.

