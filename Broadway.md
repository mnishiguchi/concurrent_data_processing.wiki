
## RabitMQ

- a message broker

```sh
rabbitmqctl status

brew services start rabbitmq
brew services stop rabbitmq
brew services restart rabbitmq

# list all the running services
brew services list
```

### Admin dashboard

- http://localhost:15672
- use the default username guest with password guest to log in.

### Publish message

- use this to test our data-ingestion pipeline
- the payload could be anything

```elixir
# When payload is `musical,1`, the message will look like:
%Broadway.Message{
  acknowledger: {BroadwayRabbitMQ.Producer,
   %AMQP.Channel{
     conn: %AMQP.Connection{pid: #PID<0.1301.0>},
     custom_consumer: nil,
     pid: #PID<0.1310.0>
   },
   %{
     client: BroadwayRabbitMQ.AmqpClient,
     delivery_tag: 1,
     on_failure: :reject_and_requeue,
     on_success: :ack,
     redelivered: false
   }},
  batch_key: :default,
  batch_mode: :bulk,
  batcher: :default,
  data: "musical,1",
  metadata: %{
    amqp_channel: %AMQP.Channel{
      conn: %AMQP.Connection{pid: #PID<0.1301.0>},
      custom_consumer: nil,
      pid: #PID<0.1310.0>
    }
  },
  status: :ok
}
```

## Reducing Logs from BroadwayRabbitMQ

- The amqp client, which broadway_rabbitmq uses, could generate lots of debug messages.
- This debug output actually comes from `:lager`, which is similar to Elixir’s Logger.
- We can turn off non-critical logs. See https://hexdocs.pm/amqp/readme.html#troubleshooting-faq

## Error handling

- if an unhandled exception happens in your business logic, the message will be marked as failed
- You can manually mark a message as failed using `Broadway.Message.failed/2`
- useful when you want to discard messages that you don’t want to process.
- when a message fails dueto an error, the `:status` field value will be `{:error, error, stacktrace}`

### `handle_failed/3`

- configure acknowledgements on a per-message basis
- a place to check what messages have failed and why and decide on further action

## Choosing the right requeue strategy

> If you use the :reject_and_requeue setting, messages will be redelivered indefinitely. You can put a limit on retries by configuring the time to live (TTL) for messages using a policy, or use a dead-letter queue.

- https://www.rabbitmq.com/ttl.html
- https://hexdocs.pm/broadway_rabbitmq/BroadwayRabbitMQ.Producer.html#module-choosing-the-right-requeue-strategy

## Batching messages

- group relevant messages together to perform operations in bulk
- For example: rather than inserting tickets in the database one by one, we will group them together, and perform a single “insert all” operation
- Static batching and dynamic batching

```elixir
%Broadway.BatchInfo{
  batch_key: :default,
  batcher: :default,
  partition: nil,
  size: 3
}
```

### Static batching

- when you know how to group your messages in advance

### Dynamic batching

- when messages contain dynamic data
- define batches at runtime using `:batch_key`
- set `:batch_key` on the message using `Broadway.Message.put_batch_key/2` in your `handle_message/3` callback
- The batch key is then used to partition the data within each batch for each batcher group.

## Publish message using AMQP library

```elixir
send_messages = fn num_messages ->
  # Connect to the RabbitMQ server, using the default port and credentials
  {:ok, connection} = AMQP.Connection.open()
  # Once you have the connection, you can open a channel and start publishing messages to a queue
  {:ok, channel} = AMQP.Channel.open(connection)

  Enum.each(1..num_messages, fn _ ->
    event = Enum.random(["cinema", "musical", "play"])
    user_id = Enum.random(1..3)
    AMQP.Basic.publish(channel, "", "bookings_queue", "#{event},#{user_id}")
  end)

  AMQP.Connection.close(connection)
end
```
