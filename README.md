# p2p-link

Serverless WebRTC for two peers, in Rust/wasm. The handshake travels as text
a human can carry — a link, a QR code, a paste — and comes back as an open
DataChannel. No signalling server, no accounts; one STUN lookup is the only
infrastructure touched.

Extracted from [P2P Minesweeper](https://github.com/RenanLopes77/minesweeper),
where it carries real games between phones and laptops over the open internet.

## What's inside

- **`session`** — the whole handshake as a headless state machine.
  [`Session`] makes offers, answers pasted links, guards against stale
  connections (era generations), and reports everything through a [`Hooks`]
  struct. It never touches the page: what a link looks like on screen, what
  "connected" means, what to say when the peer vanishes — all yours.
- **`net`** — WebRTC primitives: non-trickle offer/answer, ICE gathering with
  a cap (mobile carriers routinely leave one address family to time out),
  connection-state tracing with a reconnect grace period, and a loopback
  self-test that exercises the whole stack in one tab.
- **`sdp`** — field-level SDP compaction. A data-channel-only SDP is a page
  of boilerplate around five facts; this sends the facts (~130 bytes) and
  rebuilds the file, falling back to deflate for SDPs it doesn't fully
  recognise. The difference between a QR code that scans and one that doesn't.
- **`zip`**, **`b64`** — deflate via the browser's `CompressionStream` (no
  dependency, no wasm bytes) and unpadded base64url.

Deliberately **non-trickle** and **two-peer**: the point is that a human
carries the handshake, so there is no live signalling channel to trickle
over. TURN is out of scope — no relay means no server bill and no middleman.

## Using it

```toml
[dependencies]
p2p-link = { git = "https://github.com/RenanLopes77/p2p-link" }
```

```rust
use p2p_link::{Hooks, LinkKind, Session, net};

let sess = Session::new(Hooks {
    on_role: Box::new(|is_host| { /* claim your seat */ }),
    on_link: Box::new(|kind, link| { /* show/copy/QR the link */ }),
    on_channel: Box::new(|ch, _| { /* store it; it's what you send on */ }),
    on_open: Box::new(|is_host| { /* connected — send your opening state */ }),
    on_message: Box::new(|bytes| { /* bytes from the peer */ }),
    on_drop: Box::new(|| { /* channel gone; your state survives */ }),
    on_reset: Box::new(|| { /* back to the state the page loads in */ }),
});

sess.host();                    // → on_link(Offer, url)
sess.accept(&pasted, true);     // answer an offer, or finish as host
sess.join_url_offer();          // auto-answer a #o= fragment in the URL
```

Status lines land wherever you point them: `net::on_note` (single current
line) and `net::on_log` (running transcript). Console logging is always on.

Smallest complete consumer: the [shared tally demo](https://github.com/RenanLopes77/minesweeper/tree/master/demo-counter)
(~280 lines, page included). The full game's DOM adapter is
[`shell/src/sig.rs`](https://github.com/RenanLopes77/minesweeper/blob/master/shell/src/sig.rs).

Pairs well with [`eventlog`](https://github.com/RenanLopes77/minesweeper/tree/master/eventlog),
the replicated Lamport-clock log the game syncs over — but nothing here
requires it; the channel carries whatever bytes you give it.

## Versioning

No crates.io release yet. `Cargo.lock` pins the exact commit; update with
`cargo update -p p2p-link`. Trust boundaries (pasted links are hostile input:
size caps, checked decodes, no panics) are load-bearing — see the module docs
before changing them.
