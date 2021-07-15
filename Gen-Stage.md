# Gen Stage

## Back-pressure

- a book event organizer -> a famous writer giving autographs (data: people)
- farmers -> consumers (data: vegetables)
- farmers -> restaurants -> consumrs (data: vegetables)

## Events and demands

- Events move from left to right
- Demands move from right to left

```
---- flow of data ----->
Stage -> Stage -> Stage
<---- demand -----------
```

## Subscribing at runtime

- use sync_subscribe/3 and async_subscribe/3
- useful when consumers and/or producers are created dynamically at runtime

## Consumer demand

- default: 500..1000
- questionnaire:
  - How long does it take to process a single event vs 100 vs 1000?
  - How often do Producers produce new events?
  - Can Consumer's processing be delayed?
  - What system resources are available to me?

## Buffering events

- default `:buffer_size` option:
  - `:producer` : 10,000 events
  - `:producer_consumer`: `:infinity`
- default `buffer_keep` option:
  - `:last`
- when the buffer_size limit is exceeded, we will receive a warning, telling us how many events were dropped from the buffer and for which producer

## [Erlang queue](https://erlang.org/doc/man/queue.html)

- a great option when implementing your own queue for storing produced events and pending demand option

## Consumer supervisor

- Useful when we want to use multiple consumers to process events one by one, concurrently
- automatically starts a process for each event and passes the event as an argument to that process when it receives a list of events from a producer
- a special type of supervisor that works similarly to a `Consumer`
- restart the process in case of an error
- easy to scale; just increase `:max_demand` in `ConsumerSupervisor` module
- https://hexdocs.pm/gen_stage/ConsumerSupervisor.html

### Worker process

- can be `Task.start_link`, `GenServer` processes etc
- Keep in mind that all child processes must exit with reason `:normal` or `:shutdown`, so the supervisor can re-issue demand. You can do this by returning `{:stop, :normal, state}` from a process callback when you’re ready to terminate it.

## How to find out number of logical cores at runtime?

```elixir
# get the number of logical cores available programmatically
System.schedulers_online()

# could be useful if you want to set ConsumerSupervisor’s max_demand dynamically, for example:
max_demand = System.schedulers_online() * 2
```

## When to use GenStage stages

- according to the runtime needs, typically when you need to provide back-pressure or leverage concurrency

## When to use Registry

- when adding more than one processes of the same type

## Dispatcher

- takes care of sending the events when `:producer` and `:producer_consumer` stages send events to consumers
- default: `DemandDispatcher`
- https://hexdocs.pm/gen_stage/GenStage.Dispatcher.html

### DemandDispatcher

- default dispatcher

### BroadcastDispatcher

- useful when you have different types of consumers subscribed to the same producer, and need the same data, but for different purposes
- each consumer can opt-in for specific events and discard the rest
- Configure `selector` in the Consumer module

```elixir
def init(state) do
  selector =
    fn incoming_event ->
      # return `true` to accept it, or `false` to reject it.
    end

  subscribe_to = [
    {SomeProducer, selector: selector}
  ]

  {:consumer, state, subscribe_to: subscribe_to}
end
```

### PartitionDispatcher

- configure the hash function in the Producer module
- subscribe to a partition in the Consumer module

```elixir
# Producer

def init(state) do
  hash =
    fn event ->
      # assign a partition (bucket) or `:none` to ignore it
      {event, :c}
    end

  dispatcher_opts = [
    partitions: [:a, :b, :c],
    hash: hash
  ]

  {:producer, state, dispatcher: {GenStage.ParitionDispatcher, dispatcher_opts}}
end
```

```elixir
# Consumer

subscribe_to = [
  {SomeProducer, partition: :b}
]

{:consumer, state, subscribe_to: subscribe_to}
```
