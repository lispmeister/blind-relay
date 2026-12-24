# Blind relay for Blood

The `blind_relay` package implements blind-relay 1.4.0 pairing on Protomux. Its dependencies are sibling Blood packages `protomux` and `compact-encoding`.

Create a `Session.client` or `Session.server` per authenticated message stream. For HyperDHT the channel ID is the client's public key. An empty slice selects the default channel. Send `open()` or `open_with_handshake(bytes)`, then pass each complete incoming message to `recv`. Send returned `Send` events back on the same transport. A refusal, close or malformed message ends the session. Disconnect it from the server on termination.

The client requests `pair(is_initiator, token, id)` with its local UDX stream ID and a shared 32-byte token. Use `token()` for fresh relay credentials. The client matches confirmations by both token and role. A pending token may be cancelled with `unpair`, which also works after confirmation.

On the relay, pass `Pair` events from server sessions to a shared `Server.pair(session_id, pair)`. A completed `Link` identifies both client sessions and their UDX stream IDs. Allocate the responder's relay stream first, then the initiator's, and connect them in both directions. Send each session a confirmation via `Session.pair` with that session's role, the shared token and its relay stream ID. Pass `Unpair` events to `Server.unpair` and call `Server.disconnect` when a session ends. The transport owner manages UDX delivery, timeouts and stream teardown.

Each session allows 1,024 pending requests. `Server.new(capacity)` bounds waiting and active tokens together. The server requires opposite roles on distinct sessions, ignores duplicate roles and active-token reuse, and limits cancellation to participating sessions. Wire flags are restricted to the known role bit. IDs and sequence fields fit 32 bits. Pair requests and confirmations emit sequence zero.

Run `blood test blind_relay --engine vm` and `blood test blind_relay --engine native`. Quince's `interop/relay/pairing/verify.mjs` tests pairing against both pinned JavaScript roles over in-memory transports. UDX data forwarding is a separate integration test.
