# Messages

The client and server exchange a series of defined messages over an established websocket connection. The client only ever sends a single type of message, the Command message. With the Command message a client is able to instruct the server to perform some kind of action. In response, the server will reply with one or more messages. The different types of Messages are briefly explained below.

## COMMAND (client)

## ACK (server)

## EVENT (server)

## DONE (server)

## ERROR (server)

## Message schemas - client-side
[@TODO properly define these with JSON Schema](https://github.com/orgs/Eventz-Framework/projects/1#card-42113624)

### Command
```
{
  "type": "COMMAND",
  "uuid": String,
  "seq": 1,
  "command": String,
  "payload": Object
}
```
Of particular significance here is the `uuid`. This globally unique identifier is created by the client and is then used by the server to tag each response message that is sent back. Each message that is tagged with the same UUID belongs to the same command-response "conversation".

The `seq` (or sequence) value is also of significance. For the Command message it is always 1, but the sequence numbers for the collection of messages in a conversation with the same UUID can be used to ensure that the ordering of the messages is correct.

The `command` indicates the type of the command and is used on the server to validate and process the instruction. Finally `payload` is the command's associated data.

