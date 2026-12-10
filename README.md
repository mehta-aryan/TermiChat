# TermiChat

A multi-client terminal chat server and client written in **C++17** on raw **POSIX TCP sockets** and threads, with a custom binary protocol and no third-party libraries.

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Linux-333?logo=linux&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Chat:** public messages, private messages (`/msg`), online user list, join and leave notices.
- **Custom protocol:** length-prefixed binary framing (version 2) with 11 message types.
- **Server-owned identity:** unique, case-insensitive usernames. The server assigns the sender name and timestamp on every message.
- **Terminal UI:** raw-mode line editor with history, per-user colors, word wrapping and UTF-8 support. Falls back to plain line output for pipes and scripts.
- **Robustness:** handshake and send timeouts, a connection limit, graceful shutdown and sanitization of untrusted text on both sides.

## Quick start

**Requirements:** Linux, a C++17 compiler and `make`. A UTF-8 locale is optional (the client falls back to ASCII symbols).

```sh
git clone https://github.com/mehta-aryan/TermiChat.git
cd TermiChat
make                                        # builds both binaries

./termichat_server 12345                    # terminal 1
./termichat_client localhost 12345 alice    # terminal 2
./termichat_client localhost 12345 bob      # terminal 3
```

To connect from another machine, use one of the LAN addresses printed in the server's start-up banner.

## Usage

| Program | Arguments | Defaults |
|---|---|---|
| `termichat_server` | `[port]` | `12345` |
| `termichat_client` | `[host] [port] [username]` | `localhost`, `12345`; prompts for a username on a terminal |

Both accept `-h` / `--help`. Usernames are 1-16 characters from `A-Z a-z 0-9 _ -`; `server` and `system` are reserved.

| Command | Effect |
|---|---|
| `/help` | Show the command list |
| `/users` | List who is online |
| `/msg <user> <text>` | Send a private message; you receive a copy as confirmation |
| `/clear` | Clear the screen (interactive mode only) |
| `/quit` | Leave (also `Ctrl+C`, or `Ctrl+D` on an empty line) |

**Editor keys:** arrows, `Home`/`End` (`Ctrl+A`/`Ctrl+E`), `Delete`, `Backspace`, `Ctrl+U` (clear line), `Ctrl+W` (delete word), `Ctrl+L` (redraw), `Up`/`Down` (last 50 lines).

Chat lines are limited to 1024 bytes. Set `NO_COLOR` to disable colors.

## Architecture

```mermaid
flowchart LR
    C["Clients"] -->|TCP connect| A["Accept thread<br/>poll, limits, reaping"]
    A -->|spawns| T["Per-connection thread<br/>receive and dispatch"]
    C -->|frames| T
    T <-->|register, lookup, snapshot| R[("Registry<br/>name → session")]
    T -->|"send, one mutex per session"| O["Recipient sockets"]
    O --> C
```

The client runs two threads: a receiver that renders incoming events, and a main thread that `poll()`s stdin and sends frames. All terminal output goes through one mutex-guarded `Screen` class, so redraws do not tear the input line.

| Path (`src/`) | Responsibility |
|---|---|
| `server.*` | Accept loop, client sessions, registry, routing, limits, shutdown, logging |
| `client.*` | Join handshake, receiver and input threads, commands |
| `protocol.*` | Framing and payload codecs |
| `socket_utils.*` | RAII socket, `send_all`, `recv_all` |
| `terminal.*` | Raw mode, signals, window size, key decoding |
| `line_editor.*` | UTF-8 aware editing buffer and history |
| `render.*` | Pure functions that turn events into terminal lines |
| `text_utils.*` | Username rules and text sanitization |

## Wire protocol

```text
| 4-byte length (big-endian) | 1-byte type | payload (max 2048 bytes) |
```

The length covers the type byte and payload, and is validated **before** any buffer is allocated.

| # | Type | Direction | Payload |
|---|---|---|---|
| 1 | `JOIN` | C → S | username |
| 2 | `JOIN_OK` | S → C | username |
| 3 | `JOIN_ERR` | S → C | reason |
| 4 | `SAY` | C → S | text |
| 5 | `MSG` | S → C | `timestamp\|sender\|text` |
| 6 | `SYSTEM` | S → C | `timestamp\|kind\|text` |
| 7 | `LIST_REQ` | C → S | empty |
| 8 | `LIST_RES` | S → C | `name1,name2,...` |
| 9 | `QUIT` | C → S | empty |
| 10 | `PRIV_SAY` | C → S | `target\|text` |
| 11 | `PRIV_MSG` | S → C | `timestamp\|from\|to\|text` |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: JOIN alice
    S->>C: JOIN_OK, then SYSTEM welcome
    C->>S: SAY hello
    S->>C: MSG (broadcast, including sender)
    C->>S: QUIT, then FIN
    S->>C: FIN
```

## Design decisions

**Framing over a byte stream.** TCP does not preserve message boundaries. `recv_all` and `send_all` loop over partial transfers and retry on `EINTR`, and a clean disconnect is distinguished from a truncated frame.

**Locking.**

| Lock | Protects | Held during socket I/O |
|---|---|---|
| `registry_mutex_` | Username → session map | No |
| `send_mutex_` (per session) | Frame writes, so they never interleave | Yes |
| Log mutex | One log line | No |

The lock order is `send_mutex_` → `registry_mutex_` → log mutex. No thread holds two send mutexes.

**Snapshot broadcast.** The server copies the recipients' `shared_ptr`s under the registry lock, releases it, then sends. Slow sockets never block joins or lookups, and a descriptor cannot be closed and reused while a broadcaster still holds it.

**Atomic join.** Name check and insert happen in one critical section. The new session's send lock is held until `JOIN_OK` is written, so it is always the first frame the client receives.

**Backpressure.** `SO_SNDTIMEO` (5 s) bounds a blocked `send()`; a client that stops reading is dropped. A receive timeout (10 s) removes connections that never send `JOIN`.

**Graceful shutdown.** On `SIGINT`/`SIGTERM` the server closes the listener, sends a shutdown notice under a shared 300 ms deadline, calls `shutdown()` on every socket to wake blocked threads, joins all threads and logs a summary. A second signal exits immediately.

**Untrusted input.** Invalid UTF-8 is replaced and control characters are stripped, which blocks terminal escape injection. Writes use `MSG_NOSIGNAL`, so a vanished peer produces an error instead of `SIGPIPE`. Private message content is never logged.

## Errors and exit codes

| Code | Meaning |
|---|---|
| `0` | Normal quit, or orderly server shutdown |
| `1` | Setup or network failure, lost connection, or rejected join |
| `2` | Invalid arguments or username |
| `128+signal` | Server received a second signal during shutdown |

A malformed frame, unknown type or oversized chat message drops only the offending connection. The default limit is 64 connections.

## Testing

```sh
make test    # unit tests, then the end-to-end smoke test three times
```

- **Unit tests** (no external framework): framing, payload codecs, text and username helpers, and the terminal UI modules.
- **Smoke test:** drives the real binaries with multiple concurrent clients, checking message delivery and ordering per sender, non-interleaved frames, private-message isolation, protocol violations and abrupt disconnects.

To run under sanitizers, rebuild from clean:

```sh
make clean
make CXXFLAGS='-std=c++17 -g -O1 -pthread -fsanitize=address,undefined' \
     LDFLAGS='-pthread -fsanitize=address,undefined' test

make clean
make CXXFLAGS='-std=c++17 -g -O1 -pthread -fsanitize=thread' \
     LDFLAGS='-pthread -fsanitize=thread' test
```

To inspect traffic, capture with Wireshark using `tcp.port == 12345` and follow the TCP stream.

## Limitations

- No encryption or authentication; traffic is plaintext.
- IPv4 only.
- Thread-per-client; an `epoll` event loop would be needed to scale much further.
- Broadcasts send sequentially, so a stalled recipient can delay delivery to those after it until its send times out.
- No message history, persistence or rate limiting.
- The handshake timeout measures inactivity, not total handshake time; the client has no `JOIN_OK` timeout.

## Project history

The first version relayed raw bytes through `ncat --broker` from Bash, so usernames were client-supplied and unverifiable. This rewrite replaces it with a dedicated server, client and protocol. The original is kept in the `legacy-bash` branch.

## License

MIT. See [LICENSE](LICENSE).