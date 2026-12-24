# Blind relay for Blood

The `blind_relay` package implements blind-relay 1.4.0 pairing on Protomux. Its dependencies are sibling Blood packages `protomux` and `compact-encoding`.

Create a `Session.client` or `Session.server` per authenticated message stream. For HyperDHT the channel ID is the client's public key. An empty slice selects the default channel. Send `open()` or `open_with_handshake(bytes)`, then pass each complete incoming message to `recv`. Send returned `Send` events back on the same transport. A refusal, close or malformed message ends the session. Disconnect it from the server on termination.

The client requests `pair(is_initiator, token, id)` with its local UDX stream ID and a shared 32-byte token. Use `token()` for fresh relay credentials. The client matches confirmations by both token and role. A pending token may be cancelled with `unpair`, which also works after confirmation.

On the relay, pass `Pair` events from server sessions to a shared `Server.pair(session_id, pair)`. A completed `Link` identifies both client sessions and their UDX stream IDs. Allocate the responder's relay stream first, then the initiator's, and connect them in both directions. Send each session a confirmation via `Session.pair` with that session's role, the shared token and its relay stream ID. Pass `Unpair` events to `Server.unpair` and call `Server.disconnect` when a session ends. The transport owner manages UDX delivery, timeouts and stream teardown.

Each session allows 1,024 pending requests. `Server.new(capacity)` bounds waiting and active tokens together. The server requires opposite roles on distinct sessions, ignores duplicate roles and active-token reuse, and limits cancellation to participating sessions. Wire flags are restricted to the known role bit. IDs and sequence fields fit 32 bits. Pair requests and confirmations emit sequence zero.

Run `blood test blind_relay --engine vm` and `blood test blind_relay --engine native`. Quince's `interop/relay/pairing/verify.mjs` tests pairing against both pinned JavaScript roles over in-memory transports. UDX data forwarding is a separate integration test.

## One-pair relay service

The data plane uses sibling `hyperdht`, `dht-rpc` and `libudx` packages. Bind two HyperDHT listeners and pass them to `serve`, responder first. Supply a relay identity, a nonzero absolute monotonic deadline and admission policies for both addresses and authenticated identities. Each peer calls `connect` with its corresponding port, the pinned relay key, a fresh shared pairing token, its own identity and the expected peer identity.

Each authenticated control stream carries a Protomux channel. The relay requires matching tokens and distinct peers with opposite roles. After confirming the IDs it transfers the two bound sockets to the forwarder. This preserves their observed addresses. It accepts only the expected source and assigned stream ID, rewrites bytes 4–7 of each UDX packet and forwards to the opposite endpoint. It exits after both FINs are acknowledged or at the deadline. The peers authenticate each other with a separate IK exchange on the paired UDX stream and derive their own SecretStream keys.

The native service supports one pair per invocation. Both parties arrange the relay endpoints and pairing token separately. The Protomux messages and pairing interoperate with JavaScript. The two-port service, control socket handoff and in-stream IK framing are specific to Blood peers.

## Live JavaScript-compatible relay

For the HyperDHT 6.29.0 path, negotiate the two peers' Noise IK session first. Check the authenticated key and the remote payload before using the advertised relay. Both peers call `negotiate(seed, relay, address, token, is_token_owner, local_id, deadline_ns)`. The party supplying the selected relay token uses the initiator pairing role, independent of the end-to-end Noise role. The API returns an authenticated control connection and a relay stream ID. Pass these immediately to `hyperdht.relay_open(move control, remote_id, mut session, initiator, local_id, deadline_ns)`, or release on cancellation via `hyperdht.relay_cancel`. The client then uses the normal HyperDHT write, end, pump and close APIs. No additional IK framing occurs on the data stream.

`serve_live` accepts a pair of listeners in either order, with either pairing role on each. It opens and services the first control while polling the other listener. `serve_pair` takes already authenticated control connections instead. One invocation serves one pair. The relay rejects ID collisions and token mismatches, and aborts on matching unpair, control EOF, control loss or deadline, including while a request is pending.

`serve_live` uses one absolute deadline for the entire invocation. For a persistent service, call `serve_live_with_timeout(move one, move two, seed, accept_deadline_ns, session_ns, allow, authorize)`. The first authenticated control starts a fresh `session_ns` budget for accepting its partner, pairing and forwarding. Subsequent traffic cannot extend the budget. A zero duration preserves the original absolute deadline.

Both UDX IDs for each client share that client's original endpoint and UDP socket. Only opaque UDX packets with the negotiated destination ID from the authenticated endpoint are forwarded. The relay changes only their destination stream IDs. Each endpoint validates and decrypts records using the original peer-to-peer Noise keys. After forwarding both final acknowledgments, the relay lets clients close their own controls so a reset cannot immediately overtake an acknowledgment. Cleanup waits at most 200 ms, bounded by the caller's deadline.

Run the Quince `interop/relay/mixed` suite for live JS and Blood loopback checks. The native relay currently binds a port per control connection. JS relays accept both clients on one port.
