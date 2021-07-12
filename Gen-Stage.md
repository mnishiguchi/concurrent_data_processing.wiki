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

## Using multiple consumers

- TL;DR: Start multiple consumers

```elixir
defmodule PageConsumer do
  use GenStage

  def child_spec(id) do
    Supervisor.child_spec(__MODULE__, id: {__MODULE__, id})
  end

  ...
```

```elixir
defmodule Cdp.Application do
  use Application

  @impl true
  def start(_type, _args) do
    children = [
      PageProducer,
      PageConsumer.child_spec(1),
      PageConsumer.child_spec(2)
    ]

    opts = [strategy: :one_for_one, name: Cdp.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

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

- automatically starts a process for each event and passes the event as an argument to that process when it receives a list of events from a producer
