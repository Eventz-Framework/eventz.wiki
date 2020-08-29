The Service class is called in the command handler Lambdas. It takes a Command and obtains a tuple of Events, persisting them to an event store before returning them to the calling code.

[[images/eventz-service-class-diagram.png]]
