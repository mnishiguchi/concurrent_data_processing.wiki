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
