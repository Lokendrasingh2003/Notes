# Complete WebSocket Learning Notes (Lessons 1–8)

A step-by-step guide to learning WebSockets with **Node.js, the `ws` package, React, and JWT authentication**.

These notes combine the WebSocket lessons covered so far:

1. WebSocket fundamentals
2. Broadcasting messages
3. Rooms and private messaging
4. Connection lifecycle, heartbeat, and reconnection concepts
5. React integration
6. Creating a reusable React WebSocket hook
7. Automatic reconnection with exponential backoff
8. JWT authentication

The examples use a Windows, PowerShell, VS Code, Node.js, and React/Vite development setup.

---

# Table of contents

- [Lesson 1 — WebSocket fundamentals](#lesson-1--websocket-fundamentals)
- [Lesson 2 — Broadcasting](#lesson-2--broadcasting)
- [Lesson 3 — Rooms and private messaging](#lesson-3--rooms-and-private-messaging)
- [Lesson 4 — Lifecycle, heartbeat, and reconnection concepts](#lesson-4--lifecycle-heartbeat-and-reconnection-concepts)
- [Lesson 5 — React integration](#lesson-5--react-integration)
- [Lesson 6 — Custom React WebSocket hook](#lesson-6--custom-react-websocket-hook)
- [Lesson 7 — Automatic reconnection](#lesson-7--automatic-reconnection)
- [Lesson 8 — JWT authentication](#lesson-8--jwt-authentication)
- [Core concepts quick reference](#core-concepts-quick-reference)
- [Interview questions](#interview-questions)
- [What to learn next](#what-to-learn-next)

---

# Lesson 1 — WebSocket fundamentals

## 1. What is WebSocket?

WebSocket is a communication protocol that provides a persistent, two-way connection between a client and a server.

With a normal HTTP request, the client sends a request and the server sends a response. The client generally has to make another request to receive new information.

With WebSockets, the connection stays open. Both the client and server can send messages whenever they need to.

### HTTP vs WebSocket

| HTTP | WebSocket |
|---|---|
| Request-response communication | Two-way communication |
| Client normally initiates each request | Either side can send messages |
| Requests are independent | Connection stays open |
| Useful for normal APIs and page data | Useful for chat, live updates, and collaboration |

Examples of WebSocket use cases:

- Chat applications
- Live notifications
- Multiplayer games
- Live dashboards
- Collaborative editing
- Real-time tracking

## 2. `ws://` and `wss://`

| Address | Meaning |
|---|---|
| `ws://` | WebSocket without TLS encryption |
| `wss://` | WebSocket protected by TLS encryption |

Use `ws://` for local development. Use `wss://` in production.

## 3. WebSocket connection lifecycle

A typical connection follows this flow:

1. The browser requests a WebSocket connection.
2. The server accepts the HTTP upgrade handshake.
3. The connection becomes open.
4. Client and server exchange messages.
5. Either side can close the connection.

```text
Browser
   |
   | WebSocket handshake
   v
Node.js WebSocket server
   |
   | Connection accepted
   v
Persistent connection
   |
   +------ Client sends message
   |
   +------ Server sends message
   |
   v
Connection closes
```

## 4. Create the backend project

In PowerShell:

```powershell
mkdir websocket-backend
cd websocket-backend
npm init -y
npm install ws
```

Update `package.json`:

```json
{
  "name": "websocket-backend",
  "version": "1.0.0",
  "description": "Real-time chat backend using Node.js and WebSockets",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "dependencies": {
    "ws": "^8.18.0"
  }
}
```

Create `server.js`:

```js
const WebSocket = require("ws");

const PORT = 8080;

const wss = new WebSocket.Server({ port: PORT });

console.log(`WebSocket server running on port ${PORT}`);

wss.on("connection", (socket) => {
  console.log("A client connected");

  socket.send("Welcome to the WebSocket server!");

  socket.on("message", (message) => {
    const text = message.toString();

    console.log("Message from client:", text);

    socket.send(`Server received: ${text}`);
  });

  socket.on("close", () => {
    console.log("Client disconnected");
  });

  socket.on("error", (error) => {
    console.error("WebSocket error:", error.message);
  });
});
```

Run it:

```powershell
npm run dev
```

## 5. Connect using a browser

Open a browser console and run:

```js
const socket = new WebSocket("ws://localhost:8080");

socket.onopen = () => {
  console.log("Connected to server");
  socket.send("Hello Server!");
};

socket.onmessage = (event) => {
  console.log("Message from server:", event.data);
};

socket.onclose = () => {
  console.log("Connection closed");
};

socket.onerror = (error) => {
  console.error("WebSocket error:", error);
};
```

### Important browser WebSocket events

| Event | Meaning |
|---|---|
| `open` | Connection successfully opened |
| `message` | A message arrived |
| `close` | Connection closed |
| `error` | A connection or communication error occurred |

### Important server-side events with `ws`

```js
socket.on("message", (message) => {});
socket.on("close", () => {});
socket.on("error", (error) => {});
```

**Lesson 1 takeaway:** A WebSocket is a persistent connection. Once connected, either side can send data without repeatedly creating HTTP requests.

---

# Lesson 2 — Broadcasting

## 1. What is broadcasting?

Broadcasting means sending one message to multiple connected clients.

For example, in a chat application, when one user sends a message, the server can send it to every connected user.

The `ws` package provides:

- `wss`: the WebSocket server that manages connections.
- `socket`: one client's WebSocket connection.
- `wss.clients`: a collection of connected client sockets.

## 2. Broadcast to every connected client

```js
const WebSocket = require("ws");

const wss = new WebSocket.Server({ port: 8080 });

wss.on("connection", (socket) => {
  console.log("Client connected");

  socket.on("message", (message) => {
    const text = message.toString();

    wss.clients.forEach((client) => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(text);
      }
    });
  });
});
```

The server loops over all connected clients and sends the message to each open connection.

## 3. Understand `readyState`

Before sending a message, check whether the socket is open:

```js
client.readyState === WebSocket.OPEN
```

The WebSocket states are:

| Constant | Value | Meaning |
|---|---:|---|
| `WebSocket.CONNECTING` | 0 | Connection is being established |
| `WebSocket.OPEN` | 1 | Connection is open |
| `WebSocket.CLOSING` | 2 | Connection is closing |
| `WebSocket.CLOSED` | 3 | Connection is closed |

## 4. Broadcast to everyone except the sender

Sometimes the sender does not need to receive their own message back from the server.

```js
wss.clients.forEach((client) => {
  if (
    client !== socket &&
    client.readyState === WebSocket.OPEN
  ) {
    client.send(message.toString());
  }
});
```

The condition `client !== socket` excludes the sender.

## 5. Broadcast flow

```text
Client A sends "Hello"
          |
          v
    WebSocket server
          |
     +----+----+
     |         |
     v         v
  Client B  Client C
  receives  receives
  message   message
```

**Lesson 2 takeaway:** Use `wss.clients` to iterate over connections, and check `readyState` before sending.

---

# Lesson 3 — Rooms and private messaging

## 1. What is a room?

A room is a group of connected clients. Messages sent to a room are delivered only to clients who have joined that room.

Examples:

- `developers`
- `designers`
- `support`
- `project-alpha`

Rooms are an application-level feature. The basic WebSocket protocol does not provide built-in rooms.

## 2. Use `Map` and `Set`

We can represent rooms like this:

```js
const rooms = new Map();
```

Each room contains a `Set` of sockets:

```js
rooms.set("developers", new Set());
```

We can also keep a mapping of user IDs to sockets:

```js
const users = new Map();
```

For example:

```text
users:
  user-1 -> socket A
  user-2 -> socket B

rooms:
  developers -> [socket A, socket B]
  designers  -> [socket C]
```

## 3. Create a room

```js
function createRoom(roomName) {
  if (!rooms.has(roomName)) {
    rooms.set(roomName, new Set());
  }

  return rooms.get(roomName);
}
```

## 4. Join a room

```js
function joinRoom(socket, roomName) {
  const room = createRoom(roomName);
  room.add(socket);
}
```

## 5. Leave a room

```js
function leaveRoom(socket, roomName) {
  const room = rooms.get(roomName);

  if (!room) return false;

  const removed = room.delete(socket);

  if (room.size === 0) {
    rooms.delete(roomName);
  }

  return removed;
}
```

If the room becomes empty, we remove it from the map.

## 6. Send a message to a room

```js
function broadcastToRoom(roomName, data) {
  const room = rooms.get(roomName);

  if (!room) return;

  room.forEach((client) => {
    if (client.readyState === WebSocket.OPEN) {
      client.send(JSON.stringify(data));
    }
  });
}
```

## 7. Private messaging

Private messaging means sending a message to one specific connected user.

We can use the `users` map:

```js
const recipient = users.get(recipientUserId);

if (recipient && recipient.readyState === WebSocket.OPEN) {
  recipient.send(
    JSON.stringify({
      type: "private_message",
      from: senderUserId,
      message: "Hello!",
    })
  );
}
```

This only works when the recipient is connected and the user ID mapping is valid.

## 8. Use JSON message types

A client can send different message types.

Join a room:

```json
{
  "type": "join_room",
  "room": "developers"
}
```

Send a room message:

```json
{
  "type": "room_message",
  "room": "developers",
  "message": "Hello developers!"
}
```

Leave a room:

```json
{
  "type": "leave_room",
  "room": "developers"
}
```

Send a private message:

```json
{
  "type": "private_message",
  "to": "recipient-user-id",
  "message": "Hello privately!"
}
```

The server should parse and validate every incoming message:

```js
function handleMessage(socket, rawMessage) {
  let data;

  try {
    data = JSON.parse(rawMessage.toString());
  } catch {
    socket.send(JSON.stringify({
      type: "error",
      message: "Invalid JSON",
    }));
    return;
  }

  if (
    !data ||
    typeof data !== "object" ||
    Array.isArray(data) ||
    typeof data.type !== "string"
  ) {
    socket.send(JSON.stringify({
      type: "error",
      message: "Invalid message structure",
    }));
    return;
  }

  // Handle each supported data.type here.
}
```

## 9. Clean up rooms on disconnect

When a client disconnects, remove its socket from every room:

```js
function removeFromAllRooms(socket) {
  for (const [roomName, room] of rooms.entries()) {
    room.delete(socket);

    if (room.size === 0) {
      rooms.delete(roomName);
    }
  }
}
```

Call this in the socket's `close` handler.

**Lesson 3 takeaway:** Use a `Map` of room names to `Set` objects containing sockets. Always clean up disconnected sockets.

---

# Lesson 4 — Lifecycle, heartbeat, and reconnection concepts

## 1. WebSocket ready states

A WebSocket connection has four states:

| State | Value | Meaning |
|---|---:|---|
| `CONNECTING` | 0 | Connection is being established |
| `OPEN` | 1 | Connection is ready |
| `CLOSING` | 2 | Closing handshake is in progress |
| `CLOSED` | 3 | Connection is closed |

Example:

```js
if (socket.readyState === WebSocket.OPEN) {
  socket.send("Hello");
}
```

## 2. What is a heartbeat?

A heartbeat helps the server detect connections that are no longer responding.

For example, a laptop may lose its network connection without the server immediately receiving a clean disconnect event.

The `ws` package supports WebSocket Ping/Pong control frames:

- Server sends a Ping frame.
- The client automatically responds with a Pong frame.
- Server records that the connection is alive.
- If the expected Pong does not arrive, the server can terminate the stale connection.

## 3. Heartbeat implementation

Set the connection as alive:

```js
wss.on("connection", (socket) => {
  socket.isAlive = true;

  socket.on("pong", () => {
    socket.isAlive = true;
  });
});
```

Add a heartbeat interval:

```js
const heartbeatInterval = setInterval(() => {
  wss.clients.forEach((socket) => {
    if (socket.isAlive === false) {
      return socket.terminate();
    }

    socket.isAlive = false;

    if (socket.readyState === WebSocket.OPEN) {
      socket.ping();
    }
  });
}, 10000);
```

The `ws` library automatically handles Pong responses from browser clients.

## 4. `close()` vs `terminate()`

| Method | Meaning |
|---|---|
| `socket.close()` | Starts a graceful closing handshake |
| `socket.terminate()` | Immediately destroys the connection |

Use `close()` for normal shutdown. Use `terminate()` when a connection is unresponsive and needs to be removed.

## 5. Reconnection concept

A closed WebSocket cannot be reopened. The client must create a new WebSocket instance.

Basic example:

```js
function connect() {
  const socket = new WebSocket("ws://localhost:8080");

  socket.onopen = () => {
    console.log("Connected");
  };

  socket.onclose = () => {
    console.log("Disconnected. Retrying...");
    setTimeout(connect, 1000);
  };
}

connect();
```

This is only a basic demonstration. A production implementation should use backoff, cleanup, retry controls, and protection against duplicate connections.

## 6. Exponential backoff

Instead of retrying every second, gradually increase the waiting time.

Formula:

```text
delay = min(initialDelay × 2^(attempt - 1), maxDelay)
```

Example with a 1-second initial delay and 30-second maximum:

| Attempt | Delay |
|---:|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |
| 6 | 30 seconds maximum |

**Lesson 4 takeaway:** Heartbeats detect stale connections. Reconnection creates a new socket. Exponential backoff avoids retrying too aggressively.

---

# Lesson 5 — React integration

## 1. Create a React project

Open another PowerShell terminal:

```powershell
npm create vite@latest websocket-frontend -- --template react
cd websocket-frontend
npm install
npm run dev
```

Vite normally runs the frontend at:

```text
http://localhost:5173
```

Keep the Node.js WebSocket backend running at:

```text
ws://localhost:8080
```

## 2. Why use React hooks?

| Hook | Purpose |
|---|---|
| `useState` | Stores values that affect the UI |
| `useRef` | Stores a mutable value without causing a re-render |
| `useEffect` | Creates and cleans up the connection |

## 3. Basic React WebSocket integration

Example `App.jsx`:

```jsx
import { useEffect, useRef, useState } from "react";

function App() {
  const socketRef = useRef(null);

  const [status, setStatus] = useState("disconnected");
  const [messages, setMessages] = useState([]);
  const [message, setMessage] = useState("");

  useEffect(() => {
    const socket = new WebSocket("ws://localhost:8080");

    socketRef.current = socket;
    setStatus("connecting");

    socket.onopen = () => {
      setStatus("connected");
    };

    socket.onmessage = (event) => {
      setMessages((previous) => [
        ...previous,
        event.data,
      ]);
    };

    socket.onerror = (error) => {
      console.error("WebSocket error:", error);
    };

    socket.onclose = () => {
      setStatus("disconnected");
    };

    return () => {
      socket.close();
      socketRef.current = null;
    };
  }, []);

  const sendMessage = (event) => {
    event.preventDefault();

    const socket = socketRef.current;

    if (!socket || socket.readyState !== WebSocket.OPEN) {
      return;
    }

    socket.send(message);
    setMessage("");
  };

  return (
    <div>
      <h1>WebSocket Chat</h1>
      <p>Status: {status}</p>

      <form onSubmit={sendMessage}>
        <input
          value={message}
          onChange={(event) => setMessage(event.target.value)}
          placeholder="Enter a message"
        />
        <button type="submit">Send</button>
      </form>

      <h2>Messages</h2>

      {messages.map((item, index) => (
        <p key={index}>{item}</p>
      ))}
    </div>
  );
}

export default App;
```

## 4. How the React connection works

1. Component mounts.
2. `useEffect` creates a WebSocket connection.
3. `onopen` updates the connection status.
4. `onmessage` receives server messages.
5. `setMessages` updates React state.
6. React re-renders the UI.
7. Component unmounts and cleanup closes the socket.

React Strict Mode can intentionally run an extra effect setup/cleanup cycle during development. This can produce an additional connection in the backend logs.

**Lesson 5 takeaway:** `useRef` holds the socket, `useEffect` manages its lifecycle, and `useState` updates the UI.

---

# Lesson 6 — Custom React WebSocket hook

## 1. Why create a custom hook?

Keeping connection logic inside `App.jsx` can make the component difficult to maintain.

A custom hook lets us move the WebSocket logic into a reusable function.

Example usage:

```js
const {
  status,
  messages,
  sendMessage,
} = useWebSocket("ws://localhost:8080");
```

## 2. Project structure

```text
websocket-frontend/
└── src/
    ├── hooks/
    │   └── useWebSocket.js
    ├── App.jsx
    ├── App.css
    └── main.jsx
```

## 3. Create `src/hooks/useWebSocket.js`

```js
import {
  useCallback,
  useEffect,
  useRef,
  useState,
} from "react";

function useWebSocket(url) {
  const socketRef = useRef(null);

  const [status, setStatus] = useState("disconnected");
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    if (!url) return;

    const socket = new WebSocket(url);

    socketRef.current = socket;
    setStatus("connecting");

    socket.onopen = () => {
      setStatus("connected");
    };

    socket.onmessage = (event) => {
      try {
        const data = JSON.parse(event.data);

        setMessages((previousMessages) => [
          ...previousMessages,
          data,
        ]);
      } catch (error) {
        console.error("Invalid server message:", error);
      }
    };

    socket.onerror = (error) => {
      console.error("WebSocket error:", error);

      if (socketRef.current === socket) {
        setStatus("error");
      }
    };

    socket.onclose = () => {
      if (socketRef.current === socket) {
        socketRef.current = null;
        setStatus("disconnected");
      }
    };

    return () => {
      if (socketRef.current === socket) {
        socketRef.current = null;
      }

      socket.close();
    };
  }, [url]);

  const sendMessage = useCallback((data) => {
    const socket = socketRef.current;

    if (!socket || socket.readyState !== WebSocket.OPEN) {
      console.log("WebSocket is not connected");
      return false;
    }

    socket.send(JSON.stringify(data));
    return true;
  }, []);

  const clearMessages = useCallback(() => {
    setMessages([]);
  }, []);

  return {
    status,
    messages,
    sendMessage,
    clearMessages,
  };
}

export default useWebSocket;
```

## 4. Use the hook in `App.jsx`

This version works with the earlier backend that sends JSON messages such as `welcome`, `joined_room`, and `room_message`.

```jsx
import { useState } from "react";
import useWebSocket from "./hooks/useWebSocket";

function App() {
  const {
    status,
    messages,
    sendMessage,
    clearMessages,
  } = useWebSocket("ws://localhost:8080");

  const [room, setRoom] = useState("developers");
  const [message, setMessage] = useState("");

  const handleJoinRoom = () => {
    sendMessage({
      type: "join_room",
      room,
    });
  };

  const handleSendMessage = (event) => {
    event.preventDefault();

    if (!message.trim()) return;

    const sent = sendMessage({
      type: "room_message",
      room,
      message,
    });

    if (sent) {
      setMessage("");
    }
  };

  const roomMessages = messages.filter(
    (item) => item.type === "room_message"
  );

  return (
    <div>
      <h1>WebSocket Chat</h1>
      <p>Status: {status}</p>

      <div>
        <input
          value={room}
          onChange={(event) => setRoom(event.target.value)}
          placeholder="Room name"
        />

        <button
          onClick={handleJoinRoom}
          disabled={status !== "connected"}
        >
          Join Room
        </button>
      </div>

      <form onSubmit={handleSendMessage}>
        <input
          value={message}
          onChange={(event) => setMessage(event.target.value)}
          placeholder="Type a message"
        />

        <button
          type="submit"
          disabled={status !== "connected"}
        >
          Send
        </button>
      </form>

      <h2>Messages</h2>

      {roomMessages.map((item, index) => (
        <div key={index}>
          <strong>{item.from}</strong>
          <p>{item.message}</p>
        </div>
      ))}

      <button onClick={clearMessages}>Clear Messages</button>
    </div>
  );
}

export default App;
```

## 5. Important concepts

| Concept | Purpose |
|---|---|
| `useRef` | Stores the WebSocket connection |
| `useEffect` | Creates and cleans up the connection |
| `useState` | Stores status and received messages |
| `useCallback` | Keeps function references stable |
| `onopen` | Detects successful connection |
| `onmessage` | Receives server messages |
| `onclose` | Detects connection closure |
| `send()` | Sends data to the server |

**Lesson 6 takeaway:** The hook manages the connection; React components use the data and functions returned by the hook.

---

# Lesson 7 — Automatic reconnection

## 1. Why do we need reconnection?

If the backend crashes or the network drops, the WebSocket connection closes.

Our previous hook does not reconnect automatically.

A reconnecting client must create a new WebSocket instance. It cannot reopen a closed instance.

## 2. Exponential backoff

We increase the waiting time between retry attempts.

```text
delay = min(initialDelay × 2^(attempt - 1), maxDelay)
```

For a 1-second initial delay and 30-second maximum:

| Attempt | Waiting time |
|---:|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |
| 6 | 30 seconds |

## 3. Updated `useWebSocket.js` with reconnection

Replace the previous hook with:

```js
import {
  useCallback,
  useEffect,
  useRef,
  useState,
} from "react";

function useWebSocket(url) {
  const socketRef = useRef(null);

  const retryTimeoutRef = useRef(null);
  const stableConnectionTimerRef = useRef(null);
  const retryAttemptsRef = useRef(0);

  const [status, setStatus] = useState("disconnected");
  const [messages, setMessages] = useState([]);
  const [enabled, setEnabled] = useState(true);
  const [reconnectKey, setReconnectKey] = useState(0);

  const MAX_DELAY = 30000;
  const INITIAL_DELAY = 1000;

  useEffect(() => {
    if (!url || !enabled) {
      setStatus("disconnected");
      return;
    }

    let active = true;

    function connect() {
      if (!active) return;

      if (
        socketRef.current &&
        (
          socketRef.current.readyState === WebSocket.OPEN ||
          socketRef.current.readyState === WebSocket.CONNECTING
        )
      ) {
        return;
      }

      setStatus("connecting");

      const socket = new WebSocket(url);
      socketRef.current = socket;

      socket.onopen = () => {
        if (!active) return;

        setStatus("connected");

        stableConnectionTimerRef.current = setTimeout(() => {
          retryAttemptsRef.current = 0;
        }, 10000);
      };

      socket.onmessage = (event) => {
        if (!active) return;

        try {
          const data = JSON.parse(event.data);

          setMessages((previousMessages) => [
            ...previousMessages,
            data,
          ]);
        } catch (error) {
          console.error("Invalid server message:", error);
        }
      };

      socket.onerror = (error) => {
        console.error("WebSocket error:", error);
      };

      socket.onclose = () => {
        if (!active) return;

        if (socketRef.current === socket) {
          socketRef.current = null;
        }

        clearTimeout(stableConnectionTimerRef.current);

        retryAttemptsRef.current += 1;

        const delay = Math.min(
          INITIAL_DELAY * Math.pow(
            2,
            retryAttemptsRef.current - 1
          ),
          MAX_DELAY
        );

        setStatus("reconnecting");

        console.log(
          `Reconnecting in ${delay / 1000} seconds...`
        );

        retryTimeoutRef.current = setTimeout(() => {
          connect();
        }, delay);
      };
    }

    connect();

    return () => {
      active = false;

      clearTimeout(retryTimeoutRef.current);
      clearTimeout(stableConnectionTimerRef.current);

      const socket = socketRef.current;
      socketRef.current = null;

      if (socket) {
        socket.close();
      }
    };
  }, [url, enabled, reconnectKey]);

  const sendMessage = useCallback((data) => {
    const socket = socketRef.current;

    if (!socket || socket.readyState !== WebSocket.OPEN) {
      console.log("WebSocket is not connected");
      return false;
    }

    socket.send(JSON.stringify(data));
    return true;
  }, []);

  const clearMessages = useCallback(() => {
    setMessages([]);
  }, []);

  const disconnect = useCallback(() => {
    setEnabled(false);
  }, []);

  const reconnect = useCallback(() => {
    setEnabled(true);
    setReconnectKey((previous) => previous + 1);
  }, []);

  return {
    status,
    messages,
    sendMessage,
    clearMessages,
    disconnect,
    reconnect,
  };
}

export default useWebSocket;
```

## 4. Understand the important logic

### Prevent duplicate connections

```js
if (
  socketRef.current &&
  (
    socketRef.current.readyState === WebSocket.OPEN ||
    socketRef.current.readyState === WebSocket.CONNECTING
  )
) {
  return;
}
```

This avoids creating another connection while an existing one is open or connecting.

### Calculate the retry delay

```js
retryAttemptsRef.current += 1;

const delay = Math.min(
  1000 * Math.pow(2, retryAttemptsRef.current - 1),
  30000
);
```

### Schedule the next connection

```js
retryTimeoutRef.current = setTimeout(() => {
  connect();
}, delay);
```

### Reset retry attempts after a stable connection

```js
stableConnectionTimerRef.current = setTimeout(() => {
  retryAttemptsRef.current = 0;
}, 10000);
```

This avoids resetting the retry counter immediately if the server accepts and then quickly drops a connection.

### Intentionally disconnect or reconnect

```js
const disconnect = useCallback(() => {
  setEnabled(false);
}, []);

const reconnect = useCallback(() => {
  setEnabled(true);
  setReconnectKey((previous) => previous + 1);
}, []);
```

## 5. Rejoin rooms after reconnection

A room contains the old socket connection. When the client reconnects, it gets a new socket and must join the room again.

In `App.jsx`:

```jsx
useEffect(() => {
  if (status === "connected") {
    sendMessage({
      type: "join_room",
      room: "developers",
    });
  }
}, [status, sendMessage]);
```

This sends the join request each time the connection becomes active.

## 6. Test reconnection

1. Start the backend.
2. Start the frontend.
3. Open the application.
4. Stop the backend with `Ctrl + C`.
5. Observe the status changing to `reconnecting`.
6. Restart the backend.
7. Wait for the next retry.
8. Observe the status changing to `connected`.
9. Confirm the client joins the room again.

## 7. Production considerations

- **Jitter:** Add a random amount to retry delays so many clients do not reconnect at exactly the same time.
- **Retry limits:** Some applications should stop after a maximum number of attempts.
- **Authentication errors:** Do not retry forever with a permanently invalid or expired token.
- **Message queue:** This hook does not queue messages while disconnected. If `sendMessage()` returns `false`, the application must decide whether to let the user retry.
- **Cleanup:** Always cancel pending timers and close the connection when the component no longer needs it.

**Lesson 7 takeaway:** Reconnection requires a new socket, exponential backoff, timer cleanup, and room rejoining.

---

# Lesson 8 — JWT authentication

## 1. Why do we need authentication?

Until now, anyone who knows the WebSocket URL can connect.

We need to verify that a user is logged in before accepting their WebSocket connection.

JWT stands for **JSON Web Token**.

A JWT has three parts:

```text
xxxxx.yyyyy.zzzzz
```

| Part | Purpose |
|---|---|
| Header | Token type and signing algorithm |
| Payload | Claims such as user ID, role, and expiration |
| Signature | Allows the server to verify token integrity |

JWT payloads are encoded, not encrypted by default. Do not put passwords or secrets in them.

## 2. Authentication flow

```mermaid
flowchart TD
    A[User logs in] --> B[Backend verifies credentials]
    B --> C[Backend generates JWT]
    C --> D[Frontend receives JWT]
    D --> E[Frontend opens WebSocket]
    E --> F[Token presented during handshake]
    F --> G[Backend verifies JWT]
    G --> H{Valid token?}
    H -->|Yes| I[Accept connection]
    H -->|No| J[Reject connection]
```

## 3. Install packages

Inside `websocket-backend`:

```powershell
npm install express jsonwebtoken dotenv cors
```

The `ws` package is already installed.

| Package | Purpose |
|---|---|
| `express` | Login API |
| `jsonwebtoken` | Generate and verify JWTs |
| `dotenv` | Environment variables |
| `cors` | Browser access to the HTTP login API |
| `ws` | WebSocket server |

## 4. Create `.env`

```env
PORT=8080
JWT_SECRET=replace_this_with_a_long_random_secret
JWT_EXPIRES_IN=1h
```

Use a long, random secret. Never commit `.env` to Git.

Your `.gitignore` should contain:

```gitignore
node_modules/
.env
```

## 5. Create `auth.js`

```js
const jwt = require("jsonwebtoken");

function generateToken(user) {
  return jwt.sign(
    {
      userId: user.id,
      email: user.email,
      role: user.role,
    },
    process.env.JWT_SECRET,
    {
      expiresIn: process.env.JWT_EXPIRES_IN || "1h",
    }
  );
}

function verifyToken(token) {
  return jwt.verify(token, process.env.JWT_SECRET);
}

module.exports = {
  generateToken,
  verifyToken,
};
```

`jwt.sign(payload, secret, options)` generates a token.

`jwt.verify(token, secret)` validates the signature and expiration. It throws if the token is invalid or expired.

## 6. Create `auth.routes.js`

For this learning example, use demo credentials:

```text
Email: test@example.com
Password: 123456
```

Create `auth.routes.js`:

```js
const express = require("express");
const router = express.Router();

const { generateToken } = require("./auth");

router.post("/login", (req, res) => {
  const { email, password } = req.body;

  // Demo credentials only
  if (
    email !== "test@example.com" ||
    password !== "123456"
  ) {
    return res.status(401).json({
      success: false,
      message: "Invalid email or password",
    });
  }

  // In a real application, retrieve the user from your database.
  const user = {
    id: "user123",
    email: "test@example.com",
    role: "user",
  };

  const token = generateToken(user);

  return res.status(200).json({
    success: true,
    message: "Login successful",
    token,
    user,
  });
});

module.exports = router;
```

This is a demo login only. A real application should retrieve the user from a database and compare a securely hashed password, for example with `bcrypt`.

## 7. Authenticate the WebSocket handshake

The browser's native `WebSocket` constructor does not allow arbitrary headers such as `Authorization`.

For this learning example, we pass the token in a query parameter:

```text
ws://localhost:8080?token=YOUR_JWT_TOKEN
```

The `ws` package supports `noServer` mode. This lets us verify the token before accepting the WebSocket upgrade.

### Complete authenticated `server.js`

This version combines the earlier room, private-message, broadcast, and heartbeat functionality with JWT authentication.

```js
require("dotenv").config();

const express = require("express");
const http = require("http");
const WebSocket = require("ws");

const { verifyToken } = require("./auth");

if (!process.env.JWT_SECRET) {
  throw new Error("JWT_SECRET is missing from .env");
}

const PORT = process.env.PORT || 8080;

const app = express();

app.use(express.json());

app.use(
  require("cors")({
    origin: "http://localhost:5173",
  })
);

// Login API
app.use("/api/auth", require("./auth.routes"));

const server = http.createServer(app);

// WebSocket server does not automatically handle HTTP upgrades.
const wss = new WebSocket.Server({
  noServer: true,
  maxPayload: 64 * 1024,
});

const users = new Map();
const rooms = new Map();

function sendToClient(socket, data) {
  if (socket.readyState !== WebSocket.OPEN) return false;

  socket.send(JSON.stringify(data));
  return true;
}

function broadcastToAll(data, excludeSocket = null) {
  wss.clients.forEach((client) => {
    if (
      client !== excludeSocket &&
      client.readyState === WebSocket.OPEN
    ) {
      sendToClient(client, data);
    }
  });
}

function createRoom(roomName) {
  if (!rooms.has(roomName)) {
    rooms.set(roomName, new Set());
  }

  return rooms.get(roomName);
}

function joinRoom(socket, roomName) {
  createRoom(roomName).add(socket);
}

function leaveRoom(socket, roomName) {
  const room = rooms.get(roomName);

  if (!room) return false;

  const removed = room.delete(socket);

  if (room.size === 0) {
    rooms.delete(roomName);
  }

  return removed;
}

function removeFromAllRooms(socket) {
  for (const [roomName, room] of rooms.entries()) {
    room.delete(socket);

    if (room.size === 0) {
      rooms.delete(roomName);
    }
  }
}

function broadcastToRoom(roomName, data) {
  const room = rooms.get(roomName);

  if (!room) return;

  room.forEach((client) => {
    sendToClient(client, data);
  });
}

function isValidRoomName(room) {
  return (
    typeof room === "string" &&
    /^[a-zA-Z0-9_-]{1,30}$/.test(room)
  );
}

function isValidMessage(message) {
  return (
    typeof message === "string" &&
    message.trim().length > 0 &&
    message.length <= 2000
  );
}

function handleMessage(socket, rawMessage) {
  let data;

  try {
    data = JSON.parse(rawMessage.toString());
  } catch {
    sendToClient(socket, {
      type: "error",
      message: "Invalid JSON",
    });
    return;
  }

  if (
    !data ||
    typeof data !== "object" ||
    Array.isArray(data) ||
    typeof data.type !== "string"
  ) {
    sendToClient(socket, {
      type: "error",
      message: "Invalid message structure",
    });
    return;
  }

  // Join room
  if (data.type === "join_room") {
    if (!isValidRoomName(data.room)) {
      sendToClient(socket, {
        type: "error",
        message: "Invalid room name",
      });
      return;
    }

    joinRoom(socket, data.room);

    sendToClient(socket, {
      type: "joined_room",
      room: data.room,
    });

    return;
  }

  // Leave room
  if (data.type === "leave_room") {
    if (!isValidRoomName(data.room)) {
      sendToClient(socket, {
        type: "error",
        message: "Invalid room name",
      });
      return;
    }

    const success = leaveRoom(socket, data.room);

    sendToClient(socket, {
      type: "left_room",
      room: data.room,
      success,
    });

    return;
  }

  // Room message
  if (data.type === "room_message") {
    const { room, message } = data;

    if (!isValidRoomName(room) || !isValidMessage(message)) {
      sendToClient(socket, {
        type: "error",
        message: "Invalid room message",
      });
      return;
    }

    const roomMembers = rooms.get(room);

    if (!roomMembers || !roomMembers.has(socket)) {
      sendToClient(socket, {
        type: "error",
        message: "Join the room first",
      });
      return;
    }

    broadcastToRoom(room, {
      type: "room_message",
      room,
      from: socket.user.id,
      message: message.trim(),
      timestamp: new Date().toISOString(),
    });

    return;
  }

  // Private message
  if (data.type === "private_message") {
    const { to, message } = data;

    if (
      typeof to !== "string" ||
      !isValidMessage(message)
    ) {
      sendToClient(socket, {
        type: "error",
        message: "Invalid private message",
      });
      return;
    }

    const recipient = users.get(to);

    if (!recipient || recipient.readyState !== WebSocket.OPEN) {
      sendToClient(socket, {
        type: "error",
        message: "Recipient is not connected",
      });
      return;
    }

    sendToClient(recipient, {
      type: "private_message",
      from: socket.user.id,
      message: message.trim(),
    });

    sendToClient(socket, {
      type: "private_message_sent",
      to,
    });

    return;
  }

  // Broadcast to everyone except sender
  if (data.type === "broadcast") {
    if (!isValidMessage(data.message)) {
      sendToClient(socket, {
        type: "error",
        message: "Invalid broadcast message",
      });
      return;
    }

    broadcastToAll(
      {
        type: "broadcast",
        from: socket.user.id,
        message: data.message.trim(),
      },
      socket
    );

    return;
  }

  sendToClient(socket, {
    type: "error",
    message: "Unknown message type",
  });
}

// Authenticate HTTP upgrade before accepting WebSocket.
server.on("upgrade", (request, socket, head) => {
  let token;

  try {
    const requestUrl = new URL(
      request.url,
      `http://${request.headers.host}`
    );

    token = requestUrl.searchParams.get("token");
  } catch {
    socket.destroy();
    return;
  }

  if (!token) {
    socket.write("HTTP/1.1 401 Unauthorized\r\n\r\n");
    socket.destroy();
    return;
  }

  let user;

  try {
    user = verifyToken(token);
  } catch {
    socket.write("HTTP/1.1 401 Unauthorized\r\n\r\n");
    socket.destroy();
    return;
  }

  // Only authenticated users reach this point.
  wss.handleUpgrade(request, socket, head, (ws) => {
    ws.user = {
      id: user.userId,
      email: user.email,
      role: user.role,
    };

    wss.emit("connection", ws, request);
  });
});

// Authenticated WebSocket connection
wss.on("connection", (socket) => {
  const userId = socket.user.id;

  // Demo policy: one active connection per user.
  const previousSocket = users.get(userId);

  if (previousSocket) {
    previousSocket.close(4001, "Logged in elsewhere");
  }

  users.set(userId, socket);
  socket.isAlive = true;

  console.log("Authenticated user connected:", userId);

  sendToClient(socket, {
    type: "welcome",
    user: socket.user,
    message: "Authenticated successfully",
  });

  broadcastToAll({
    type: "user_list",
    users: [...users.keys()],
  });

  socket.on("pong", () => {
    socket.isAlive = true;
  });

  socket.on("message", (message) => {
    handleMessage(socket, message);
  });

  socket.on("close", () => {
    removeFromAllRooms(socket);

    // Do not delete a newer connection for the same user.
    if (users.get(userId) === socket) {
      users.delete(userId);
    }

    broadcastToAll({
      type: "user_list",
      users: [...users.keys()],
    });

    console.log("User disconnected:", userId);
  });

  socket.on("error", (error) => {
    console.error("WebSocket error:", error.message);
  });
});

// Heartbeat
const heartbeatInterval = setInterval(() => {
  wss.clients.forEach((socket) => {
    if (socket.isAlive === false) {
      return socket.terminate();
    }

    socket.isAlive = false;

    if (socket.readyState === WebSocket.OPEN) {
      socket.ping();
    }
  });
}, 10000);

server.listen(PORT, () => {
  console.log(`HTTP and WebSocket server listening on ${PORT}`);
});

process.on("SIGINT", () => {
  clearInterval(heartbeatInterval);

  wss.clients.forEach((socket) => {
    socket.close(1001, "Server shutting down");
  });

  server.close(() => {
    console.log("Server closed");
    process.exit(0);
  });
});
```

## 8. Connect React using the JWT token

The existing custom hook accepts a URL. Pass a URL containing the token:

```jsx
const wsUrl = token
  ? `ws://localhost:8080?token=${encodeURIComponent(token)}`
  : null;

const {
  status,
  messages,
  sendMessage,
} = useWebSocket(wsUrl);
```

When `token` is `null`, the hook does not create a connection. After login, React updates the URL and the hook connects.

### Updated `App.jsx`

```jsx
import { useEffect, useState } from "react";
import useWebSocket from "./hooks/useWebSocket";

const API_URL = "http://localhost:8080";

function App() {
  const [email, setEmail] = useState("test@example.com");
  const [password, setPassword] = useState("123456");
  const [token, setToken] = useState(null);
  const [loginError, setLoginError] = useState("");
  const [message, setMessage] = useState("");

  const wsUrl = token
    ? `ws://localhost:8080?token=${encodeURIComponent(token)}`
    : null;

  const {
    status,
    messages,
    sendMessage,
  } = useWebSocket(wsUrl);

  const handleLogin = async (event) => {
    event.preventDefault();
    setLoginError("");

    try {
      const response = await fetch(`${API_URL}/api/auth/login`, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ email, password }),
      });

      const data = await response.json();

      if (!response.ok) {
        throw new Error(data.message || "Login failed");
      }

      setToken(data.token);
    } catch (error) {
      setLoginError(error.message);
    }
  };

  // Join the room after connection or reconnection.
  useEffect(() => {
    if (status === "connected") {
      sendMessage({
        type: "join_room",
        room: "developers",
      });
    }
  }, [status, sendMessage]);

  const handleSendMessage = (event) => {
    event.preventDefault();

    if (!message.trim()) return;

    const sent = sendMessage({
      type: "room_message",
      room: "developers",
      message,
    });

    if (sent) {
      setMessage("");
    }
  };

  const handleLogout = () => {
    setToken(null);
  };

  if (!token) {
    return (
      <div>
        <h1>Login</h1>

        <form onSubmit={handleLogin}>
          <input
            type="email"
            value={email}
            onChange={(event) => setEmail(event.target.value)}
            placeholder="Email"
          />

          <input
            type="password"
            value={password}
            onChange={(event) => setPassword(event.target.value)}
            placeholder="Password"
          />

          <button type="submit">Login</button>
        </form>

        {loginError && <p>{loginError}</p>}
      </div>
    );
  }

  const welcomeMessage = messages.find(
    (item) => item.type === "welcome"
  );

  const roomMessages = messages.filter(
    (item) => item.type === "room_message"
  );

  return (
    <div>
      <h1>Authenticated WebSocket Chat</h1>

      <p>Status: {status}</p>

      {welcomeMessage && (
        <p>Logged in as: {welcomeMessage.user.email}</p>
      )}

      <button onClick={handleLogout}>Logout</button>

      <form onSubmit={handleSendMessage}>
        <input
          value={message}
          onChange={(event) => setMessage(event.target.value)}
          placeholder="Enter your message"
        />

        <button
          type="submit"
          disabled={status !== "connected"}
        >
          Send
        </button>
      </form>

      <h2>Developers Room</h2>

      {roomMessages.map((item, index) => (
        <div key={index}>
          <strong>{item.from}</strong>
          <p>{item.message}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```

The logout handler clears the token from React state. The URL becomes `null`, triggering the hook's cleanup and closing the connection.

This example does not revoke the JWT on the backend. A copied token remains usable until it expires unless revocation or server-side sessions are implemented.

## 9. Test authentication

Start the backend:

```powershell
npm run dev
```

Start the frontend in another terminal:

```powershell
npm run dev
```

Open:

```text
http://localhost:5173
```

### Test 1 — Valid login

```text
Email: test@example.com
Password: 123456
```

Expected flow:

```text
Login successful
      |
JWT received
      |
WebSocket connection created
      |
Backend verifies JWT
      |
Connection accepted
      |
Authenticated successfully
```

### Test 2 — Invalid login

Use a wrong password:

```text
Email: test@example.com
Password: wrongpassword
```

Expected response:

```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

### Test 3 — Connect without a token

In the browser console:

```js
const socket = new WebSocket("ws://localhost:8080");
```

The server should reject the connection with an HTTP 401 response during the handshake.

### Test 4 — Invalid token

```js
const socket = new WebSocket(
  "ws://localhost:8080?token=invalid-token"
);
```

The server should reject this connection too.

## 10. Important security concepts

### Why authenticate during the handshake?

The WebSocket connection begins as an HTTP request. Our backend intercepts the upgrade:

```js
server.on("upgrade", (request, socket, head) => {
  // Verify token first.
});
```

Only after successful verification do we call:

```js
wss.handleUpgrade(request, socket, head, (ws) => {
  wss.emit("connection", ws, request);
});
```

An unauthenticated connection never reaches the normal WebSocket `connection` handler.

### Why use `socket.user`?

After verifying the JWT, we attach the verified identity to the socket:

```js
ws.user = {
  id: user.userId,
  email: user.email,
  role: user.role,
};
```

The backend can then identify the sender:

```js
from: socket.user.id
```

Do not trust a user ID sent by the frontend. A client could try to impersonate another user by changing a `from` field in a message.

### Query parameter security

This learning example uses:

```text
ws://localhost:8080?token=JWT_TOKEN
```

Tokens in URLs can appear in server logs, monitoring systems, and other infrastructure.

For production browser applications, prefer a properly configured Secure, HttpOnly, SameSite cookie or a backend-controlled session approach. Also:

- Use `wss://` in production.
- Validate the request's `Origin` against an allowlist.
- Avoid logging credentials or tokens.
- Use short-lived access tokens and a secure refresh strategy.
- Consider token revocation or server-side sessions when logout must invalidate a token.

### CORS is not WebSocket authentication

Express CORS middleware controls browser access to the HTTP login API. It does not authenticate WebSocket upgrades or replace WebSocket origin validation.

The WebSocket upgrade handler should separately check `request.headers.origin` against an allowlist in production.

### Token expiration and reconnection

If a JWT expires, the current reconnection hook will keep retrying with the same expired token. A production implementation should detect authentication failure, stop retrying with that token, obtain a fresh token through a secure refresh flow, and then reconnect.

## 11. Authentication vs authorization

These concepts are different:

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?

This lesson implements authentication. It does not yet implement role-based restrictions on rooms or messages.

Example permissions:

| Role | Possible permission |
|---|---|
| User | Join normal rooms and send messages |
| Moderator | Moderate messages or rooms |
| Admin | Send admin announcements and manage users |

The backend must enforce every permission. Do not rely on the frontend to hide restricted controls.

**Lesson 8 takeaway:** Verify the JWT before accepting the WebSocket connection, attach the verified identity to the socket, and use that identity for server-side message handling.

---

# Core concepts quick reference

| Concept | Meaning |
|---|---|
| WebSocket | Persistent, two-way communication protocol |
| `ws://` | WebSocket without TLS |
| `wss://` | WebSocket over TLS |
| `WebSocket.Server` | Node.js WebSocket server from the `ws` package |
| `wss.clients` | Connected client sockets |
| `socket` | One client's WebSocket connection |
| `readyState` | Current connection state |
| `OPEN` | Connection is ready |
| `send()` | Sends data over the connection |
| `message` | Incoming message event |
| Broadcast | Send to multiple clients |
| Room | Application-defined group of clients |
| `Map` | Stores key-value mappings |
| `Set` | Stores unique socket references |
| Ping/Pong | Heartbeat control frames |
| `close()` | Graceful connection close |
| `terminate()` | Immediate connection destruction in `ws` |
| Exponential backoff | Increasing delay between retries |
| `useRef` | Stores a mutable value without triggering a render |
| `useEffect` | Manages side effects and cleanup |
| `useState` | Stores UI state |
| Custom hook | Reusable React logic |
| JWT | Signed token containing claims |
| Authentication | Verifying who the user is |
| Authorization | Verifying what the user can do |

---

# Interview questions

## Fundamentals

1. What is WebSocket?
2. How is WebSocket different from HTTP?
3. What is the difference between `ws://` and `wss://`?
4. What happens during the WebSocket handshake?
5. What are the main WebSocket connection states?

## Broadcasting, rooms, and private messaging

6. What is broadcasting?
7. What is the difference between `wss` and `socket`?
8. What is `wss.clients`?
9. How do you send a message to everyone except the sender?
10. Does the WebSocket protocol provide built-in rooms?
11. How can you implement rooms using `Map` and `Set`?
12. How would you implement private messaging?
13. Why should disconnected sockets be removed from rooms?

## Lifecycle and reconnection

14. What is a heartbeat?
15. What are Ping and Pong frames?
16. What is the difference between `close()` and `terminate()`?
17. Why can't a closed WebSocket connection be reused?
18. What is exponential backoff?
19. What is jitter and why is it useful?
20. Why must a user rejoin rooms after reconnecting?

## React integration

21. Why use `useRef` for a WebSocket connection?
22. Why create the connection inside `useEffect`?
23. Why should the connection be closed in effect cleanup?
24. What is a custom React hook?
25. What is the purpose of `useCallback`?
26. How do you update React state when a WebSocket message arrives?

## JWT and security

27. What is JWT?
28. What are the three parts of a JWT?
29. What is the difference between `jwt.sign()` and `jwt.verify()`?
30. How can a WebSocket connection be authenticated?
31. Why does the browser WebSocket API not allow arbitrary Authorization headers?
32. Why should the backend not trust a user ID sent by the frontend?
33. What happens when a JWT expires?
34. What is the difference between authentication and authorization?
35. Why should production applications use `wss://`?
36. Why is putting a token in a query parameter a security concern?

---

# Practice checklist

Use this checklist to track your implementation and understanding.

- [ ] Create a Node.js WebSocket server.
- [ ] Connect to it from a browser.
- [ ] Send and receive messages.
- [ ] Broadcast to all connected clients.
- [ ] Broadcast to everyone except the sender.
- [ ] Create rooms using `Map` and `Set`.
- [ ] Join and leave rooms.
- [ ] Send room messages.
- [ ] Implement private messaging.
- [ ] Remove disconnected sockets from rooms.
- [ ] Check WebSocket `readyState`.
- [ ] Implement Ping/Pong heartbeat.
- [ ] Understand graceful close vs terminate.
- [ ] Integrate WebSockets with React.
- [ ] Create a reusable `useWebSocket()` hook.
- [ ] Implement automatic reconnection.
- [ ] Rejoin rooms after reconnecting.
- [ ] Generate and verify JWTs.
- [ ] Reject WebSocket connections without valid tokens.
- [ ] Use verified server-side identity when sending messages.

---

# What to learn next

The next lessons in the learning path are:

## Lesson 9 — Authorization and Role-Based Access Control (RBAC)

- Restrict access to specific rooms.
- Allow only admins to broadcast announcements.
- Prevent normal users from accessing admin-only features.
- Validate permissions for every incoming message.
- Enforce role-based permissions using verified JWT claims.

## Lesson 10 — Redis Pub/Sub and WebSocket scaling

- Why in-memory rooms work only inside one server process.
- What happens when an application runs multiple WebSocket servers.
- Use Redis Pub/Sub to share messages between server instances.
- Scale real-time applications horizontally.

## Lesson 11 — Reliable message delivery

- Message acknowledgements.
- Delivery vs read receipts.
- Message IDs and duplicate prevention.
- Reconnection and message recovery.
- Persisting chat history in a database.

## Lesson 12 — Production-ready real-time application

- Secure WebSocket deployment with `wss://`.
- Origin validation.
- Authentication refresh and revocation.
- Rate limiting and payload validation.
- Monitoring, logging, and graceful shutdown.
- Testing and deployment.

---

**End of Lessons 1–8.**

Keep the earlier lesson examples as learning exercises. The authenticated `server.js` in Lesson 8 is the latest combined backend example; it replaces the earlier unauthenticated backend when you reach the JWT lesson.
