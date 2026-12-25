# Jelly gRPC streaming protocol specification

**This document is the specification of the Jelly gRPC streaming protocol (publish/subscribe mechanism). It is intended for implementers of Jelly libraries and applications.** If you are looking for a user-friendly introduction to Jelly, see the [Jelly index page](index.md).

This document is accompanied by the [Jelly Protobuf reference](reference.md) and the Protobuf definition itself ([`grpc.proto`]({{ git_proto_link('grpc.proto') }})).

The following assumptions are used in this document:

- This document uses the [specification for the Jelly-RDF serialization format](serialization.md). For streams with version tag 1 or 2 (Jelly-RDF 1.0.x and 1.1.x), the [Jelly-RDF 1.1 specification]({{ rdf_1_1_link() }}) is used instead – see [earlier versions](serialization.md#earlier-versions).
- All strings in the mentioned Protobuf messages are assumed to be UTF-8 encoded.
- Standard gRPC status codes are used, as defined in [gRPC documentation](https://grpc.github.io/grpc/core/md_doc_statuscodes.html).

| Document information | |
| --- | --- |
| **Author:** | [Piotr Sowiński](https://ostrzyciel.eu) ([Ostrzyciel](https://github.com/Ostrzyciel)) |
| **Version:** | {{ proto_version() }} |
| **Date:** | {{ git_revision_date_localized }} |
| **Permanent URL:** | [`https://w3id.org/jelly/{{ proto_version() }}/specification/streaming`](https://w3id.org/jelly/{{ proto_version() }}/specification/streaming) |
| **Document status**: | {{ specification_status() }} |

!!! info

    The key words "MUST", "MUST NOT", "REQUIRED", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

!!! note

    The "Note" blocks in this document are not part of the specification, but rather provide additional information for implementers.

## Conformance

Implementations MAY choose to implement only a subset of the following specification. In this case, they SHOULD clearly specify which parts of the specification they implement. In the rest of this specification, the keywords "MUST", "MUST NOT", etc. refer to full (not partial) implementations.

## Versioning

The streaming protocol follows the [Semantic Versioning 2.0](https://semver.org/) scheme. The version of the gRPC streaming protocol is equal to the version of the corresponding serialization format (1:1 equivalence). The version of the protocol is specified in the stream options – see the [serialization specification](serialization.md#versioning) for details.

!!! note
    
    Releases of the protocol are published on [GitHub](https://github.com/Jelly-RDF/jelly-protobuf/releases).

### Backward compatibility

Implementations SHOULD ensure backward compatibility. To achieve backward compatibility, the implementation MUST be able to respond to all RPCs from the previous releases of the protocol with the same MAJOR version. The implementation MAY also be able to respond to RPCs from previous releases of the protocol with a different MAJOR version.

!!! note

    The RPCs have not changed since version 1.0.0, so clients and servers using different 1.x versions can always call each other. What has changed is the contents of the stream frames: Jelly-RDF 1.2 uses the column layout, while 1.0 and 1.1 use the row layout (see [earlier versions](serialization.md#earlier-versions)). A client that supports only Jelly-RDF 1.1 cannot read a 1.2 stream. It should request version tag 2, and the server then has to either respond with a stream in the row layout, or return an error – see [stream options handling](#stream-options-handling).

### Forward compatibility

Forward compatibility is not guaranteed. Implementations MAY be able to respond to RPCs from future releases of the protocol with the same MAJOR version. Implementations MAY also be able to respond to RPCs from future releases of the protocol with a different MAJOR version.

## Actors and implementations

The Jelly gRPC streaming protocol assumes there to be two actors: the server and the client. These actors can both play the role of the producer or the consumer of the stream (see [serialization specification](serialization.md#actors-and-implementations)), depending on the direction of the stream.

Implementations may include only the server, only the client, or both.

## Protocol specification

The protocol specifies a simple publish/subscribe mechanism topics identified with UTF-8 strings. The client can subscribe to a topic and receive messages published to that topic by the server. The client can also publish messages to a topic.

The described protocol is implemented as a gRPC service `RdfStreamService` ([reference](reference.md#rdfstreamservice)).

!!! note

    The protocol does not specify what happens to the messages on the server – this is NOT a broker or message queue specification. The protocol is meant to enable point-to-point communication, but can also be used to implement a broker or a similar service (see [Usage notes](#usage-notes) below).

    You can also ignore the topics and use the protocol as a simple streaming protocol.

### Topics

Topics are identified with UTF-8 strings. The topic string MUST be valid UTF-8. There are no further restrictions on the topic string.

!!! note

    The topic can be whatever you like – it can also be empty. It is up the user to decide what to use the topics for, or if to use them at all.

### Subscribing to a stream

The client subscribes to a stream from the server with the `SubscribeRdf` RPC ([reference](reference.md#rdfstreamservice)). The RPC is initiated with an `RdfStreamSubscribe` message ([reference](reference.md#rdfstreamsubscribe)) from the client. The message includes two OPTIONAL fields:

- `topic` (1) – the topic to subscribe to. The default is an empty string.
- `requested_options` (2) – the stream options requested by the client ([`RdfStreamOptions`](reference.md#rdfstreamoptions)). If this field is not set, the client does not request any specific options.

The server MUST respond with either a stream of [`RdfStreamFrame`](reference.md#rdfstreamframe) messages or an error.

#### Stream options handling

The client MAY request specific options for the stream it subscribes to. In that case, the client MUST include the `requested_options` field in the `RdfStreamSubscribe` message. The server SHOULD respond with a stream that uses options that are compatible with the options requested by the client. If the server cannot respond with a stream that uses options that are compatible with the options requested by the client, the server MUST respond with the `INVALID_ARGUMENT` error.

The following rules are used to determine if the options are compatible. All rules MUST be satisfied for the options to be compatible. In the table, `x` is the value requested by the client. A field that is not set has its default value.

| Option | Client request | Server response |
| --- | --- | --- |
| `stream_name` | `x` | MAY be `x` |
| `physical_type` | `x` | MUST be `x` |
| `generalized_statements` | `x` | MUST be `x` or false |
| `rdf_star` | `x` | MUST be `x` or false |
| `stream_type` | `x` | MUST be `x` |
| `rdf_version` | `x` | see [below](#rdf-version-handling) |
| `max_name_table_size` | `x` | MUST be <= `x` |
| `max_prefix_table_size` | `x` | MUST be <= `x` |
| `max_datatype_table_size` | `x` | MUST be <= `x` |
| `logical_type` | `x` | MAY be `x`, see [below](#logical-stream-type-handling) |
| `version` | `x` | MUST be <= `x` |

The options in the server's response MUST also be valid for the version tag they declare. Some of the fields are used only in some versions:

- `stream_type` and `rdf_version` are used only in streams with version tag 3 (Jelly-RDF 1.2.x).
- `generalized_statements`, `rdf_star`, and `logical_type` are used only in streams with version tags 1 and 2 (Jelly-RDF 1.0.x and 1.1.x).

If the server [restates the stream options](serialization.md#restating-the-stream-options) later in the stream, the restated options MUST be compatible with the options requested by the client, too.

!!! note

    `RDF_STREAM_TYPE_FLAT` is the default value of `stream_type`. A client that wants to receive a stream of RDF Messages in Jelly-RDF 1.2 must therefore explicitly request `RDF_STREAM_TYPE_MESSAGES`.

!!! note

    In Jelly-RDF 1.2, `max_name_table_size` must be at least 128. If a client requests a smaller name table, the server cannot respond with a Jelly-RDF 1.2 stream.

!!! note

    The server should implement some limits for the stream options it supports, for example the maximum size of the name table. Otherwise, a client may request a name table that takes up all the server's memory.

#### RDF version handling

The `rdf_version` field is used only in Jelly-RDF 1.2 streams. If the server responds with a stream with version tag 3, the following rules apply:

- If the client requested `RDF_VERSION_UNSPECIFIED` (the default), the server MAY respond with any `rdf_version`.
- Otherwise, the `rdf_version` in the response MUST be the requested version or a lower one, and MUST NOT be `RDF_VERSION_UNSPECIFIED`. The order of the versions, from the lowest, is: `RDF_VERSION_1_1`, `RDF_VERSION_1_2_BASIC`, `RDF_VERSION_1_2`.

!!! note

    A stream with an unspecified RDF version may contain any RDF 1.2 term, including triple terms. This is why it is not a valid response to a client that requested, for example, `RDF_VERSION_1_1`.

#### Logical stream type handling

The `logical_type` field is used only in Jelly-RDF 1.0.x and 1.1.x. In Jelly-RDF 1.2, it was replaced by `stream_type`. This section applies only if both the request and the response have version tag 1 or 2.

Logical stream type handling is entirely dependent on the server implementation:

1. The server MAY respect the client's request in the `logical_type` field in the stream options and respond with the same type.
2. The server MAY respect the client's request in the `logical_type` field in the stream options and respond with a subtype of the requested type.
3. The server MAY ignore the `logical_type` field in the client request and respond with its own type or with no type at all.
4. The server MAY respond with an `INVALID_ARGUMENT` error if the client requests a type that the server does not support with the specified physical stream type.

!!! note

    How you implement this behavior depends on your use case, possibly combining the above options. For example, you may want to allow the client to request a specific logical type, but only if it is compatible with the physical type. Or, if your server supports stream type conversion, you may want to allow the client to request a specific logical type and let the server handle the conversion.

### Publishing a stream

The client publishes a stream to the server with the `PublishRdf` RPC ([reference](reference.md#rdfstreamservice)). The RPC is initiated with a stream of [`RdfStreamFrame`](reference.md#rdfstreamframe) messages from the client. The stream MUST include at least one non-empty frame, and the first non-empty frame MUST include the [stream options](serialization.md#stream-options). After the stream successfully completes, the server MUST respond with the `RdfStreamReceived` message ([reference](reference.md#rdfstreamreceived)).

If the server cannot handle the stream with the specified options, the server MUST respond with the `INVALID_ARGUMENT` error. This also applies to stream options that are [restated](serialization.md#restating-the-stream-options) later in the stream.

## Usage notes

*This section is not part of the specification.*

The protocol is deliberately very general and unrestrictive. The pub/sub mechanism can be used in a number of ways, possibly extending the existing base protocol. The following are some examples of how the protocol can be used:

- Server publishing a number of streams, each with a different topic.
- RDF stream broker or message queue – the server acts as a "hub" aggregating RDF data sent to a topic by clients, and then forwarding it to other clients.
- Microservice chains – one service can process an RDF stream, forward it to another service, etc.

These use cases can be implemented with the protocol as-is, or by extending the protocol with additional messages and/or RPCs. In either case, the protocol provides a base layer for compatibility between different implementations.

### Stream frame size

*This section is not part of the specification.*

The size of the stream frame is not limited by the protocol, nor by gRPC itself. However, many gRPC implementations have a limit on the size of the message at around 4 MB. It is recommended to use much smaller messages (e.g., 100 KB), which will also make it easier to serialize and deserialize the messages. In Jelly-RDF 1.2, you can pick any frame size you like, because frames are only a batching mechanism. A large RDF Message can be split across many frames (see [message boundaries](serialization.md#message-boundaries)).

### Long-running streams and keep-alive pings

*This section is not part of the specification.*

The gRPC protocol does support long-running streams, but due to how it's implemented (over HTTP/2 and TCP), some networking equipment or network stack implementations may terminate a connection if there is no activity for a long time. If you are working with a stream that can be "quiet" for more than a minute, this may be a problem.

To prevent this, HTTP/2 ping frames can be used by the server to periodically ping the client, keeping the connection alive. This is implemented in many HTTP/2 libraries. For example in Apache Pekko HTTP, one needs to set the [`pekko.http.server.http2.ping-interval`](https://github.com/apache/pekko-http/blob/acc0232ee4742555c54075c998b73307a3de5c34/http-core/src/main/resources/reference.conf#L304) configuration option to a non-zero value. This is done in [Jelly-JVM's gRPC module]({{ jvm_link( 'user/grpc' ) }}) by default.

## Security considerations

*This section is not part of the specification.*

### gRPC

The Jelly gRPC streaming protocol is built on top of gRPC. Please refer to the documentation of your gRPC implementation for security considerations. See also the notes on [gRPC authentication](https://grpc.io/docs/guides/auth/).

### Jelly serialization format

All security considerations from the [Jelly serialization format specification](serialization.md#security-considerations) apply. Most relevant here is validating the stream options to prevent denial-of-service attacks. This is covered in this specification in section "[Stream options handling](#stream-options-handling)".

## Implementations

*This section is not part of the specification.*

The following implementations of the Jelly gRPC streaming protocol specification are available:

- [Jelly-JVM implementation]({{ jvm_link() }})
    - Specification version: {{ proto_version() }}
    - Partial (boilerplate) implementation based on [Apache Pekko gRPC](https://pekko.apache.org/docs/pekko-grpc/current/). Requires the end user to implement their own code for handling the streams.
