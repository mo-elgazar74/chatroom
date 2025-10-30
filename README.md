# Assignment 04 — Simple Chatroom (Go RPC)

This is a simple **chatroom** implemented using Go's `net/rpc`.  
Clients send messages to a coordinating RPC server. The server stores messages in memory and returns the **full chat history** after each message.

> **Demo video:** _Add your video link here (YouTube/Drive/etc.)_

## Features
- RPC **server** keeps a long list of all messages (in-memory).
- RPC **client**:
  - Connects to the server
  - Reads full-line input (supports spaces)
  - Sends a message via RPC
  - Prints the **entire chat history** after each send
  - Keeps running until you type `exit` (or Ctrl+C)

---

## How to Run

### 1) Start the server
```bash
go run server.go
# or custom port:
# CHAT_PORT=1235 go run server.go
```

### 2) Start one or more clients (in separate terminals)
```bash
go run client.go
# or custom address if custom port / remote host:
# CHAT_ADDR=localhost:1235 go run client.go
```

### 3) Example output
```
--- Chat History ---
One: Hi
Two: Hello How are you?
--------------------
```

---

## Code Structure

- **server.go**
  - Registers `ChatServer` as an RPC service.
  - Methods:
    - `SendMessage(ChatMessage) -> []ChatMessage`: appends a new message and returns the full history.
    - `GetHistory() -> []ChatMessage`: returns the full history (no changes).
  - Thread-safe with a mutex.

- **client.go**
  - Prompts for a username.
  - Reads full lines using `bufio.Reader` (so spaces are preserved).
  - Calls `ChatServer.SendMessage` for each message and prints history.
  - Gracefully handles server errors.

---

## Notes (per assignment)
- The client keeps running until you type `"exit"` or press **Ctrl+C**.
- We use `bufio.Reader` instead of `fmt.Scan` to read **entire lines**.
- Basic error handling included if the server goes down.

---

## Tested Environment
- Go 1.20+

---

## Repo Checklist
- [x] `server.go`
- [x] `client.go`
- [x] `README.md` (replace the demo link above with your recording)
