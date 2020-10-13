# Messages

The clients and server exchange a series of defined messages over an established websocket connection. The client only ever sends a single type of message, the Command message. With the `COMMAND` message a client is able to instruct the server to perform some kind of action. In response, the server will reply with one or more messages. The different types of messages are briefly explained below.

It's important to note that none of these messages describe the domain at all. They wrap the domain commands and domain events but are not themselves concerned at all with any specifics of the domain logic. These messages are purely for the proper functioning of the "transport layer", i.e. how domain commands and domain events are accurately exchanged between a client and a server over a websocket connection.

1. COMMAND (client)
2. ACK (server)
3. NOTIFY (server)
4. EVENT (server)
5. DONE (server)
6. ERR (server)

## Message schemas - client-side
[@TODO properly define these with JSON Schema](https://github.com/orgs/Eventz-Framework/projects/1#card-42113624)

Each message as a `msgid` which is a globally unique identifier. When the client creates its `COMMAND` message it must generate this value itself.

### COMMAND
```
{
  "type": "COMMAND",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": 1,
  "command": String,
  "payload": Object
}
```
The `route` attribute is used on the server side to send the command to the correct service for handling. In a simple application there might only be a single service, but in moderately complex apps or larger there will probably be multiple services.

Of particular significance here is the `dialog` attribute. For the `COMMAND` message alone, the `dialog` attribute is the same as its `msgid`. Once the server receives the `COMMAND` it is used to tag each response message that is sent back. Each message that is tagged with the same `dialog` belongs to the same "command-response dialog" of messages.

The `seq` (or sequence) value is also of significance. For the `COMMAND` message it is always 1, but the sequence numbers for the collection of messages in a conversation with the same `msgid` can be used to ensure that the ordering of the messages is correct.

The `command` attribute indicates the type of the command and is used on the server to validate and process the instruction. Finally the `payload` attribute is the command's associated data.

### ACK
```
{
  "type": "ACK",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": 2,
}
```
Receiving the `ACK` message indicates that the server has received and validated the `COMMAND` and that the system is now going to try and process the instruction. It is somewhat similar in meaning to an `HTTP 202 ACCEPTED` or a `SIP TRYING` message.

### NOTIFY
```
{
  "type": "NOTIFY",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": 2,
}
```
The `NOTIFY` event is the equivalent of the `ACK` event for the other subscribed clients that did not emit the `COMMAND` message. On the client side, receiving a `NOTIFY` event begins a new dialog and is equivalent to the `COMMAND + ACK` messages that the client emitting the original `COMMAND` handles. It's the `NOTIFY` message that ensures all subscribed clients are updated about what other clients are doing to modify the shared state.

### EVENT
```
{
  "type": "EVENT",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": Integer,
  "options": Array of Strings,
  "event": String,
  "payload": Object
}
```

### DONE
```
{
  "type": "DONE",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": Integer,
  "options": Array of Strings,
  "events": Array of Strings
}
```
The `events` array is an array of `msgid` strings. This is used to make sure that all of the `events` the server sent have actually been received by the client.

Options for the DONE message are always the same as the options of the last event in the series - they are just reproduced here as a convenience (it's arguably slightly easier to just read the `DONE` message rather than the last `EVENT`).

### ERR
```
{
  "type": "ERR",
  "route": String,
  "msgid": String,
  "dialog": String,
  "seq": Integer,
  "payload": Object
}
```

# Example Dialogs

## The simplest successful dialog
[[images/COMMAND-ACK-DONE.png]]

## A dialog with multiple events
[[images/COMMAND-ACK-EVENTs-DONE.png]]

## Error on validating the command sent
[[images/COMMAND-ERROR.png]]

## Error during processing of the command
[[images/COMMAND-ACK-ERROR.png]]

# Client Logic
[[images/Events-client-logic.png]]