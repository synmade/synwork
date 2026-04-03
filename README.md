# 🔗 Synwork
### A Modern Networking Layer for Roblox — Drop-in Replacement for RemoteEvents & RemoteFunctions

---

## Overview

**Synwork** is a lightweight, structured networking system for Roblox games that replaces the boilerplate-heavy `RemoteEvent` / `RemoteFunction` pattern with a clean, typed, middleware-supported API.

Instead of manually creating RemoteEvent instances in ReplicatedStorage and writing scattered `:FireServer()` / `:FireClient()` calls, Synwork gives you a **centralized registry**, **middleware pipeline**, **request/response (invoke) support**, and **automatic rate limiting** — all from a single require.

---

## File Structure

```
src/
├── shared/
│   └── Synwork/
│       ├── init.lua          ← Main entry point (require this)
│       ├── Channel.lua       ← Per-channel logic (fire, invoke, middleware)
│       ├── Middleware.lua     ← Built-in middleware (logging, rate-limit, validation)
│       ├── Registry.lua      ← Central channel registry
│       └── Types.lua         ← Type definitions (for Luau strict mode)
└── README.md
```

Place the `Synwork/` folder inside `ReplicatedStorage` (or wherever your shared modules live).

---

## Quick Start

### 1. Define your channels (shared script or ModuleScript)

```lua
-- ReplicatedStorage/Synwork/Channels.lua
local Synwork = require(game.ReplicatedStorage.Synwork)

Synwork.register("PlayerDied",    { reliable = true })
Synwork.register("RequestData",   { reliable = true,  invoke = true })
Synwork.register("MovementSync",  { reliable = false }) -- unreliable for perf
```

### 2. Server-side (Script)

```lua
local Synwork = require(game.ReplicatedStorage.Synwork)

-- Listen for an event
Synwork.server("PlayerDied"):on(function(player, data)
    print(player.Name, "died at", data.position)
end)

-- Handle an invocation (like RemoteFunction)
Synwork.server("RequestData"):handle(function(player, key)
    return DataStore[player.UserId][key]
end)

-- Fire to a specific client
Synwork.server("PlayerDied"):fireClient(somePlayer, { position = Vector3.new() })

-- Fire to all clients
Synwork.server("PlayerDied"):fireAllClients({ position = Vector3.new() })
```

### 3. Client-side (LocalScript)

```lua
local Synwork = require(game.ReplicatedStorage.Synwork)

-- Fire to server
Synwork.client("PlayerDied"):fire({ position = humanoidRootPart.Position })

-- Invoke server (async, returns a Promise-like)
local data = Synwork.client("RequestData"):invoke("coins")
print("Coins:", data)

-- Listen for server → client fires
Synwork.client("PlayerDied"):on(function(data)
    print("You died at", data.position)
end)
```

---

## API Reference

### `Synwork.register(name, options)`

Registers a new channel. Must be called on **both server and client** (put in a shared ModuleScript).

| Option | Type | Default | Description |
|---|---|---|---|
| `reliable` | `boolean` | `true` | Use reliable (ordered) or unreliable transport |
| `invoke` | `boolean` | `false` | Allow request/response (invoke) pattern |
| `rateLimit` | `number` | `nil` | Max fires per second per player |
| `middleware` | `{fn}` | `{}` | Array of middleware functions |

---

### `Synwork.server(name)` → ServerChannel

| Method | Description |
|---|---|
| `:on(fn)` | Listen for fires from any client |
| `:handle(fn)` | Register a handler for `:invoke()` calls |
| `:fireClient(player, ...)` | Fire to a specific client |
| `:fireAllClients(...)` | Fire to every connected client |
| `:fireClients(players, ...)` | Fire to a list of clients |

---

### `Synwork.client(name)` → ClientChannel

| Method | Description |
|---|---|
| `:fire(...)` | Fire to the server |
| `:invoke(...)` | Send a request to the server, yields until response |
| `:on(fn)` | Listen for fires from the server |

---

## Middleware

Middleware functions run before a packet is processed. They receive `(context, next)` and can modify, block, or log traffic.

```lua
local Synwork = require(game.ReplicatedStorage.Synwork)
local Middleware = require(game.ReplicatedStorage.Synwork.Middleware)

Synwork.register("BuyItem", {
    rateLimit = 5, -- max 5 fires/sec per player
    middleware = {
        Middleware.logger(),            -- prints all traffic
        Middleware.schema({             -- validates payload shape
            itemId = "string",
            quantity = "number",
        }),
    }
})
```

### Built-in Middleware

| Middleware | Description |
|---|---|
| `Middleware.logger()` | Logs channel name, player, and payload |
| `Middleware.schema(shape)` | Validates payload keys and types |
| `Middleware.rateLimit(n)` | Blocks > n fires/sec (also available via register option) |
| `Middleware.serverOnly()` | Blocks any client-initiated fires (for debugging) |

---

## Reliable vs Unreliable

Synwork uses `RemoteEvent` for reliable channels and `UnreliableRemoteEvent` (added in 2023) for unreliable ones. Set `reliable = false` for high-frequency data like character position sync where dropped packets are acceptable.

```lua
Synwork.register("CharacterSync", { reliable = false })
```

---

## Comparison with Vanilla Roblox

| Feature | Vanilla | Synwork |
|---|---|---|
| Channel declaration | Manual instance creation | `Synwork.register()` |
| Type safety | None | Middleware schema validation |
| Rate limiting | Manual | Built-in per-channel |
| Invoke/response | RemoteFunction (blocks thread) | Non-blocking with timeout |
| Middleware | None | Full pipeline support |
| Unreliable transport | Manual UnreliableRemoteEvent | `reliable = false` option |
| Central registry | None | `Synwork.Registry` |

---

## License

MIT — free to use in any Roblox project, commercial or otherwise.
