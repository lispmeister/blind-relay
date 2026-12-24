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
