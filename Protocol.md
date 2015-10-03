# Conditum Protocol
The protocol is what gets sent between two peers to facilitate replication of their keys. Replication is done on an as-requested basis so that each peer only stores the data they they want from others.

## Transport
The transport between the peers can be anything that facilitates duplex communication. In the case of the JavaScript implementation, any Duplex Stream that takes bytes will suffice. The most likely transports are going to be WebSockets and TCP.

## Encoding
The data going down the wire is using the [json-rpc 2.0](http://www.jsonrpc.org/specification) protocol paired with [Line Delimited JSON](https://en.wikipedia.org/wiki/Line_Delimited_JSON). The reason for using these two standards is to enable implementations to easily reuse existing code when they can. JSON RPC supports calling methods as well as posting notifications. This allows peers to subscribe to keys from each other and then use notifications for publishing updates to those keys. Using lines for delimiting calls makes parsing of the calls a lot more simple since it's trivial to split up input by newlines in most environments.

TODO: Specify what JSON RPC calls and notifications exist