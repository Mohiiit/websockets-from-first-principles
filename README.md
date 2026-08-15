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

Plain-English, first-principles framing in four steps:

| Step | Idea | Interactive demo |
|---|---|---|
| 1 | **What is a WebSocket?** | REST = a letter (ask, one reply, closed) vs WebSocket = a phone call (one open line, either side talks). Try both, plus a side-by-side comparison table |
| 2 | **How the line gets opened** | A 3-step "play the connection" animation with **Socket.IO** server + client code side-by-side, highlighting each line as it runs |
| 3 | **Why it's better** | "Asking" (keep checking, find out late) vs "being told" (arrives instantly) — with wasted-check and lateness counters |
| 4 | **The cost** | A slider from 1 → 100,000 connections showing open lines held and how one update fans out to *one message per person* |

Language is deliberately jargon-light — analogies (letters, phone calls) over protocol terms.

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
