The `Service` class is called in the command handler Lambdas. It takes a `Command` and obtains a tuple of `Events`, persisting them to an event store before returning them to the calling code.

For each aggregate that is deployed, the 3 classes in green below must be implemented:

1. The `Aggregate` class itself
2. An `AggregateBuilder` that can create and update `Aggregates` from a tuple of `Events`
3. A `Service` class that coordinates the process, having knowledge of which methods to call and with which parameters on the `Repository` and `Aggregate` classes.

[[images/eventz-service-class-diagram.png]]
