# Question 27: How do WebSockets work, and how do you scale real-time communication across many Node.js instances?

**Difficulty:** Advanced

---

## Answer

### WebSockets

**WebSocket** (RFC 6455) provides a **persistent, full-duplex** connection over a single TCP connection. It starts as an HTTP/1.1 request with `Upgrade: websocket`; the server replies `101 Switching Protocols`, and both sides can then send **frames** at any time.

Compared to alternatives:

| Technique | Direction | Notes |
| --- | --- | --- |
| **Polling** | Client → server repeatedly | Simple; wasteful; latency = poll interval |
| **Long polling** | Server holds request until data | Works everywhere; overhead per message |
| **Server-Sent Events (SSE)** | Server → client only, over HTTP | Simple, auto-reconnect, works with HTTP/2; great for notifications/feeds |
| **WebSocket** | Bidirectional | Chat, collaboration, games, trading, live dashboards with client input |
| **WebTransport** | Bidirectional over HTTP/3 (QUIC) | Emerging |

Node.js is excellent for WebSockets: each connection is mostly idle memory + a socket, handled by the event loop without a thread per connection. Libraries: **`ws`** (fast, minimal), **Socket.IO** (rooms, acknowledgments, reconnection, fallbacks, adapters for scaling), **uWebSockets.js** (very high performance). Node 22+ also ships a global WebSocket **client**.

### Scaling challenges

1. **Stateful connections:** a client is connected to **one** instance. A message for user X produced on instance A must reach the instance holding X's socket → needs a **pub/sub backplane** (Redis pub/sub or Redis Streams, NATS, Kafka) or a dedicated routing layer.
2. **Load balancing:** long-lived connections don't rebalance automatically; new instances get only new connections. Use least-connections balancing and periodic, graceful connection draining.
3. **Sticky sessions:** required for Socket.IO's HTTP long-polling fallback (multiple requests must reach the same instance); not needed for pure WebSocket transport.
4. **Connection limits:** file descriptors (`ulimit -n`), memory per connection (buffers), LB idle timeouts (send **heartbeats/pings**).
5. **Backpressure for slow clients:** a slow consumer's send buffer grows (`ws.bufferedAmount`) — drop, coalesce, or disconnect.
6. **Authentication:** browsers can't set custom headers on WebSocket handshakes; use cookies (with `Origin` checks — Cross-Site WebSocket Hijacking!) or a short-lived token in the first message or query string.
7. **Reconnection storms:** after a deploy or outage, all clients reconnect at once → clients must use **exponential backoff with jitter**; servers should drain connections gradually.
8. **Delivery guarantees:** WebSocket messages can be lost on disconnect. For important events, persist them and let clients **resume** from a last-seen ID.

---

## How it works

```mermaid
flowchart TB
    subgraph Clients
        U1["User A (browser)"]
        U2["User B (mobile)"]
        U3["User C (browser)"]
    end
    LB["Load balancer<br/>(WebSocket-aware, idle timeout > ping interval)"]
    U1 --> LB
    U2 --> LB
    U3 --> LB
    LB --> N1["Node instance 1<br/>sockets: A"]
    LB --> N2["Node instance 2<br/>sockets: B, C"]
    N1 <-->|"publish / subscribe"| PS[("Redis pub/sub<br/>channel: room:42")]
    N2 <--> PS
    API["Order service / worker"] -->|"publish event for room:42"| PS
    N1 --> DB[("Message store<br/>(history, resume)")]
```

### How to read this diagram

- User A is connected to instance 1, users B and C to instance 2.
- When A sends a chat message to room 42, instance 1 **publishes** it to Redis; both instances are subscribed and forward it to their local sockets in that room.
- Backend services that aren't WebSocket servers (e.g., an order worker) can also publish events that reach connected users.
- Messages are persisted so clients can fetch what they missed after reconnecting.

---

## Code Example

### 1. `ws` server with auth, heartbeats, rooms, backpressure, and Redis fan-out

```javascript
// realtime-server.js
import http from 'node:http';
import { WebSocketServer } from 'ws';
import { createClient } from 'redis';
import { verifyAccessToken } from './auth.js';

const ALLOWED_ORIGINS = new Set(['https://app.example.com']);
const MAX_BUFFERED_BYTES = 1 * 1024 * 1024; // 1 MB per client

const pub = createClient({ url: process.env.REDIS_URL });
const sub = pub.duplicate();
await Promise.all([pub.connect(), sub.connect()]);

const server = http.createServer((req, res) => res.writeHead(404).end());
const wss = new WebSocketServer({ noServer: true, maxPayload: 64 * 1024 });
const rooms = new Map(); // roomId -> Set<socket> (local to this instance)

// Authenticate during the HTTP upgrade, before accepting the WebSocket
server.on('upgrade', (req, socket, head) => {
  try {
    if (!ALLOWED_ORIGINS.has(req.headers.origin)) throw new Error('Bad origin'); // prevents cross-site WebSocket hijacking
    const token = new URL(req.url, 'http://localhost').searchParams.get('token');
    const user = verifyAccessToken(token); // short-lived token issued by the API
    wss.handleUpgrade(req, socket, head, (ws) => wss.emit('connection', ws, user));
  } catch {
    socket.write('HTTP/1.1 401 Unauthorized\r\n\r\n');
    socket.destroy();
  }
});

wss.on('connection', (ws, user) => {
  ws.user = { id: user.sub };
  ws.isAlive = true;
  ws.rooms = new Set();
  ws.on('pong', () => { ws.isAlive = true; });

  ws.on('message', async (raw) => {
    let msg;
    try {
      msg = JSON.parse(raw);
    } catch {
      return ws.close(1003, 'Invalid JSON');
    }

    if (msg.type === 'join' && typeof msg.roomId === 'string') {
      // (authorization check: can this user join this room?)
      await joinRoom(ws, msg.roomId);
    } else if (msg.type === 'chat' && ws.rooms.has(msg.roomId) && typeof msg.text === 'string') {
      const event = { type: 'chat', roomId: msg.roomId, from: ws.user.id, text: msg.text.slice(0, 2000), at: Date.now() };
      await pub.publish(`room:${msg.roomId}`, JSON.stringify(event)); // fan out to ALL instances
    }
  });

  ws.on('close', () => {
    for (const roomId of ws.rooms) leaveRoom(ws, roomId);
  });
});

async function joinRoom(ws, roomId) {
  ws.rooms.add(roomId);
  if (!rooms.has(roomId)) {
    rooms.set(roomId, new Set());
    await sub.subscribe(`room:${roomId}`, (message) => broadcastLocal(roomId, message)); // first local member
  }
  rooms.get(roomId).add(ws);
}

function leaveRoom(ws, roomId) {
  const members = rooms.get(roomId);
  members?.delete(ws);
  if (members?.size === 0) {
    rooms.delete(roomId);
    sub.unsubscribe(`room:${roomId}`).catch(() => {}); // last local member left
  }
}

function broadcastLocal(roomId, message) {
  for (const client of rooms.get(roomId) ?? []) {
    if (client.readyState !== client.OPEN) continue;
    if (client.bufferedAmount > MAX_BUFFERED_BYTES) {
      client.terminate(); // slow consumer: protect server memory
      continue;
    }
    client.send(message);
  }
}

// Heartbeat: detect dead connections and keep LB idle timers from closing healthy ones
const heartbeat = setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) {
      ws.terminate();
      continue;
    }
    ws.isAlive = false;
    ws.ping();
  }
}, 30_000);

// Graceful shutdown: tell clients to reconnect elsewhere (they should use jittered backoff)
process.on('SIGTERM', () => {
  clearInterval(heartbeat);
  for (const ws of wss.clients) ws.close(1012, 'Service restart');
  server.close(() => Promise.allSettled([pub.quit(), sub.quit()]).then(() => process.exit(0)));
});

server.listen(8080);
```

### 2. Client reconnection with backoff, jitter, and resume

```javascript
// browser client
function connect(lastEventId = null, attempt = 0) {
  const token = getShortLivedToken();
  const ws = new WebSocket(`wss://rt.example.com/?token=${encodeURIComponent(token)}`);

  ws.onopen = () => {
    attempt = 0;
    ws.send(JSON.stringify({ type: 'join', roomId: 'room-42', since: lastEventId })); // ask for missed messages
  };
  ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    lastEventId = msg.id ?? lastEventId;
    render(msg);
  };
  ws.onclose = () => {
    const delay = Math.random() * Math.min(30_000, 500 * 2 ** attempt); // full jitter
    setTimeout(() => connect(lastEventId, attempt + 1), delay);
  };
}
```

## Code Explanation

- **Authentication at upgrade time:** we validate the `Origin` header (protects cookie-based setups from **Cross-Site WebSocket Hijacking**) and a short-lived token before accepting the connection. `noServer: true` lets us control the upgrade.
- **`maxPayload`** rejects oversized frames (DoS protection). Messages are validated before use.
- **Rooms:** each instance tracks only **local** sockets. It subscribes to a Redis channel when the first local member joins and unsubscribes when the last leaves, so instances only receive messages they need.
- **Fan-out via Redis pub/sub:** a chat message is published once; every subscribed instance forwards it to its local room members, including the sender's instance. (Redis pub/sub is fire-and-forget — for guaranteed delivery and history, also persist messages and use Streams or a DB for resume.)
- **Backpressure:** `bufferedAmount` shows bytes queued for a client. Slow clients beyond 1 MB are disconnected instead of growing memory unboundedly.
- **Heartbeats:** pings every 30 s detect dead connections (half-open TCP) and keep load balancers from closing idle connections (ALB default idle timeout: 60 s).
- **Graceful shutdown:** close code **1012** ("service restart") tells clients to reconnect; clients use **jittered exponential backoff** to avoid a reconnection storm and request missed messages with `since`.
- With **Socket.IO**, the equivalent scaling setup is `@socket.io/redis-adapter` (or the Redis Streams adapter) and sticky sessions if long-polling is enabled.

---

## Real-World Example

A live sports app had 400k concurrent connections across 40 Node.js instances. Goal events were published by a backend service to Redis, then fanned out by each instance to its local subscribers. During a deploy, all 400k clients reconnected within seconds, overwhelming auth and Redis. The team added jittered client backoff, rolled deployments slowly (draining 5% of connections at a time), and moved high-volume fan-out channels to a dedicated Redis cluster — deploys became invisible to users.

---

## Interview Tip

- Explain the **upgrade handshake**, **full-duplex frames**, and when **SSE** is simpler.
- For scaling, cover **pub/sub backplane, sticky sessions (only for polling fallbacks), heartbeats, LB timeouts, connection draining, reconnection storms, backpressure, and auth/origin checks**.
- Mention **delivery guarantees**: WebSocket isn't a durable queue — persist and **resume** from last event ID.
