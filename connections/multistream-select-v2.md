# Multistream Select V2

| Lifecycle Stage | Maturity      | Status | Latest Revision |
| --------------- | ------------- | ------ | --------------- |
| 1A              | Working Draft | Active | r1, 2026-12-04  |

Authors: [@jxs](https://github.com/jxs), [@sukunrt](https://github.com/sukunrt), [@richard-ramos](https://github.com/richard-ramos)

Interest Group: [@kamilsa](https://github.com/kamilsa), [@fjl](https://github.com/fjl), [@gmelodie](https://github.com/gmelodie)

## Motivation

Multistream-select v1 negotiates a protocol on every stream through a
length-prefixed, newline-terminated text exchange: both peers first send
the `/multistream/1.0.0` header, then the dialer proposes a protocol ID,
which the responder accepts by echoing it or rejects with `na`.
Application data cannot flow until that completes, and a dialer
supporting several versions proposes them one at a time, so each rejection
costs another round trip.

The set of protocols a peer supports already has a dedicated protocol.
identify exchanges the full list once per connection, and identify/push
carries updates thereafter. multistream-select v1 queries
the same knowledge again on every stream, duplicating a role that
identify already performs.

Multistream-select v2 removes that round trip: each stream opens with a
one-way declaration that application data can immediately follow, and
the receiver accepts it silently or refuses it with a reset. The
protocol list stays with identify.

## Security Negotiation

On TCP, the security protocol is selected before any handshake: the
client proposes TLS or Noise on the raw connection and the server
accepts with an echo or answers `na`, exactly as [upgrading
connections](https://github.com/libp2p/specs/blob/master/connections/README.md#upgrading-connections)
describes. multistream-select v2 keeps this exchange unchanged.

## Initial Server Client Exchange

The client opens the connection. TLS here covers both TLS over TCP and
the QUIC handshake; both carry ALPN. Over TLS it sends a ClientHello
listing `ms2/<muxer>` for each multiplexer it supports, the same
multiplexer ids again for servers that predate this specification, and
`libp2p` last when it also supports v1, in preference order as [inline
muxer negotiation](https://github.com/libp2p/specs/blob/master/connections/inlined-muxer-negotiation.md)
specifies: `["ms2/yamux/1.0.0", "/yamux/1.0.0", "libp2p"]` over TCP.
QUIC multiplexes natively, so its list carries only `["ms2",
"libp2p"]`.
Over Noise the client initiates the exchange as the initiator does in
multistream-select v1: its first handshake message carries only the
ephemeral key.

The server answers. Over TLS it selects a token it
supports from the offer, preferring an `ms2` token when it speaks
multistream-select v2, echoing it in EncryptedExtensions
[RFC 8446 §4.2](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.2), and fails the handshake with
`no_application_protocol` when none is common
[RFC 7301 §3.2](https://www.rfc-editor.org/rfc/rfc7301.html#section-3.2).

Over Noise the version is negotiated through
`multistream_select_versions`, a new field of
[`NoiseHandshakePayload`](https://github.com/libp2p/rust-libp2p/blob/master/transports/noise/src/generated/payload.proto#L11-L16): the
server announces the versions it supports in message 2, leaving the
field out when it speaks only v1.

```protobuf
message NoiseHandshakePayload {
    // The remaining fields of this message are defined by the noise
    // specification and are unchanged.
    repeated string multistream_select_versions = 5;
}
```

The client picks the first version from its own list that the server
also announced and writes it into message 3, or leaves the field out
when they share none. The server accepts that
selection only if it is one it announced, and a peer that speaks only
v2 aborts the handshake when the exchange yields v1.

The connection speaks multistream-select v2 exactly when the selected
token over TLS, or the selected version over Noise, begins with `ms2`.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    alt TLS
        C->>S: ClientHello, ALPN: ms2/yamux/1.0.0, /yamux/1.0.0, libp2p
        alt an ms2 token
            S->>C: EncryptedExtensions: ms2/yamux/1.0.0
        else a multiplexer id
            S->>C: EncryptedExtensions: /yamux/1.0.0
        else libp2p
            S->>C: EncryptedExtensions: libp2p
        else nothing in common
            S--xC: no_application_protocol alert
        end
    else Noise
        C->>S: message 1, ephemeral key
        S->>C: message 2, multistream_select_versions: [server versions]
        alt a common version
            C->>S: message 3, multistream_select_versions: [selected]
        else none in common
            C->>S: message 3, field omitted
        end
    end
    Note over C,S: selection begins with ms2 → v2, otherwise → v1
```

## Stream Management

Either peer may open a stream at any time in either direction. Every
stream on a multistream-select v2 connection begins with the byte
`0x00`, which manifests the opening peer's intention to speak a
protocol.

The protocol list travels only through identify and identify/push,
declared with `0x00` like any other protocol; multistream-select v2 has
no counterpart to v1's optional `ls` listing.

### Negotiating a Protocol

The opening peer sends `0x00` followed by an unsigned varint counting
the protocol id and its trailing newline, the same format
multistream-select v1 uses.
\```
0x00<unsigned-varint-length><protocol-id>\n
\```

The opening peer MAY send application data immediately after
the declaration, without waiting
for a reply.

The receiving peer parses the stream: on a first byte other than `0x00`,
it MUST reset the stream with error code `0x00`.
It then checks the id against the protocols it speaks.
If it speaks the protocol it accepts the declaration, sends no negotiation response,
and hands the stream to the protocol handler
If the protocol is unsupported, the receiving peer MUST
reset the stream with error code `0x01`, protocol not supported.
The opening peer treats any reset arriving before application data as a
refusal of its declaration. On yamux the error code is encoded the Length field of a WindowUpdate
frame with the RST flag; on QUIC it rides RESET_STREAM.

After a refusal the opening peer MAY open another stream and declare a
different protocol ID. A refusal does not affect the connection or any
other stream.

```mermaid
sequenceDiagram
    participant A as Opening peer
    participant B as Receiving peer
    alt first byte is 0x00
        A->>B: 0x00, varint(id length + 1), id, newline
        A->>B: application data (no wait)
        alt B speaks the protocol
            Note over B: accept, no response, stream stays open
        else B does not speak it
            B--xA: reset 0x01 protocol not supported
        end
    else Unknown first byte
        B--xA: reset 0x00 unspecified
    end
```
