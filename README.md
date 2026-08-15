# WebSockets from First Principles

An interactive, single-page tutorial that explains WebSockets from the ground up —
the problem they solve, the HTTP→WebSocket handshake (computed **live** in your
browser with real SHA-1), data frames, broadcast & rooms, how they compare to
polling/SSE, and why they strain at scale.

**▶ Live:** https://mohiiit.github.io/websockets-from-first-principles/

Everything runs client-side — no backend required. The sockets, handshakes, and
fan-out are simulated in-page, with an optional **live mode** that opens a real
WebSocket to a public echo server.

## What's inside

| Section | Interactive demo |
|---|---|
| The problem | Polling vs WebSocket, side-by-side, with wasted-request + latency counters |
| The handshake | Generates a random `Sec-WebSocket-Key` and computes `Sec-WebSocket-Accept` live (SHA-1 + base64) — matches the RFC 6455 reference value |
| Frames & a live socket | Connect (simulated or real), send messages, inspect the frame anatomy, watch the connection lifecycle |
| Many clients | Broadcast & rooms — one message, N deliveries; toggle rooms to scope fan-out |
| The alternatives | Short/long polling · SSE · WebSocket comparison |
| Scaling reality | Fan-out cost, multi-instance pub/sub, reconnection storms, room sharding |

## Run locally

It's a single static file — just open it:

```bash
open index.html          # macOS
# or serve it:
python3 -m http.server   # then visit http://localhost:8000
```

## Tech

Vanilla HTML/CSS/JS. No build step, no dependencies. `crypto.subtle` for the live
handshake hash; the WebSocket browser API for live mode.

---
Made by [Mohiiit](https://github.com/mohiiit). A follow-up ties these concepts to a
real collaborative app (CSV Collab: live CSV upload + conflict resolution).
