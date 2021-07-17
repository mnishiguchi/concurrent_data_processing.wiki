## CSV

- [Example CSV files (ourairports.com)](https://ourairports.com/data/)
- [NimbleCSV](https://hexdocs.pm/nimble_csv/NimbleCSV.html)

## Benchmarking

- :timer.tc/1
  - https://erlang.org/doc/man/timer.html#tc-1
- benchee
  - https://github.com/bencheeorg/benchee
  - https://elixirschool.com/en/lessons/libraries/benchee/

```elixir
:timer.tc(Airports, :list_open_airports, [:enum])  |> elem(0) |> div(1000)
```

## Large file

- reading from the file system itself can become a bottleneck
- consider splitting the file into multiple chunks, using a command-line utility such as `split`
- Use `File.stream!/1` for each file
- Use`Flow.from_enumerables/2` to consume all independent streams concurrently
- You can also pass the `:read_ahead` option to `File.stream!/1` to increase the number of lines read at a time

## `Flow.reduce/3`

- each reducer function will run concurrently by default
- each reducer has no knowledge of other accumulator values, which will contain duplicates.
- `Flow.group_by`, `Flow.uniq_by`, `Flow.take_sort` etc are implemented with `Flow.reduce/3`

## Flow partition

- useful when using `Flow.reduce/3`, `group_by`, `uniq_by`, `take_sort` etc
- `Flow.partition/2` uses `GenStage.PartitionDispatcher` under the hood
- Three types:
  - `{:elem, position}` for tuples where position is an integer
  - `{:key, key}` for maps where key could be either an atom or a string
  - An anonymous function returning a key, for more complex cases

## IO.inspect options

```elixir
IO.inspect(data, limit: :infinity)
```

## Windows and Triggers

- Operations like Flow.reduce/3, group_by/2, and take_sort/3 require all events to complete before producing a result.
- what if the data source keeps producing events for a really long time, or keeps producing events forever?

### [windows](https://hexdocs.pm/flow/Flow.Window.html)

- like folders for events
- All events going through Flow are grouped together by a window
- influence how reducer operations work
  - At the beginning of a window, the accumulator is reset so it can start collecting data again from scratch
- types:
  - `Flow.Window.global/0` - group all events together and close only when all events have been received
  - `Flow.Window.fixed/3` - groups events by a timestamp value on the event, using specified time duration.
  - `Flow.Window.periodic/2` - like fixed/3 but groups events by processing time.
  - `Flow.Window.count/1` - groups events when they reach the given count.

### triggers

- work like checkpoints and all trigger functions take a window as their first argument.
- When a trigger event occurs, you have the opportunity to take data out of the flow by specifying what events to emit.
- By default, every flow has an internal trigger for an event called `:done`, which occurs when there is no data left to process.
- types:
  - `Flow.Window.trigger_every/2` - triggers when you reach the given count of events.
  - `Flow.Window.trigger_periodically/3` - triggers at the specified time duration.
  - `Flow.Window.trigger/3` - used for implementing custom triggers.

## how Flow works with GenStage

### functions to work with already running stages

All functions in this group require a list of the PIDs to connect to the already running processes.

- `from_stages/2` to receive events from `:producer` stages
- `through_stages/3` to send events to `:producer_consumer` stages and receive what
they send in turn
- `into_stages/3` to send events to `:consumer `or `:producer_consumer` stages

### functions useful when you want Flow to start the GenStage processes for you

- `from_specs/2`
- `through_specs/3 `
- `into_specs/3`

### Caution When `Using into_stages/3` and `through_stages/3` with finite data

- Coordinating events and processes when using `into_stages/3` and `through_stages/3` could be complicated.
- Using them to process finite data, you have to be careful how processes exit. See:
  - https://hexdocs.pm/flow/Flow.html#into_stages/3
  - https://hexdocs.pm/flow/Flow.html#through_stages/3
