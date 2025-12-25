# Miyori Client API Specification

This document defines the interface between Miyori clients and the Miyori server.

---

## 1. Server Connection

### Base Configuration
- **Server URL**: config.json in project root ```{"server": {"port": 8000,"host": "127.0.0.1"}}```
- **Protocol**: HTTP/REST for commands, SSE for streaming
- **Content-Type**: `application/json`

---

## 2. HTTP Endpoints

### 2.1 Submit Input
Submit text input to the server for processing.

**Endpoint**: `POST /input`

**Request Body**:
```json
{
  "text": "What's the weather like?",
  "source": "text"
}
```

**Fields**:
- `text` (string, required): The user's input text
- `source` (string, required): Must be `"text"` or `"voice"` (clients typically use `"text"`)

**Success Response** (200):
```json
{
  "status": "accepted",
  "message": "Processing input"
}
```

**Busy Response** (423 Locked):
```json
{
  "detail": "System is busy processing"
}
```

**Client Behavior**:
- On 200: Input accepted, listen for response chunks on SSE stream
- On 423: System is busy, display feedback to user (e.g., flash input red, show "busy" indicator)
- Client may choose to retry after state changes to IDLE (monitor via SSE)

**Example** (Python):
```python
import requests

response = requests.post(
    f"{BASE_URL}/input",
    json={"text": user_input, "source": "text"}
)

if response.status_code == 200:
    print("Input accepted")
elif response.status_code == 423:
    print("System busy, try again")
```

---

### 2.2 Query Status
Get the current system state and wake word requirement.

**Endpoint**: `GET /status`

**Response** (200):
```json
{
  "state": "idle",
  "needs_wake_word": false
}
```

**Fields**:
- `state` (string): Current system state
  - `"idle"`: Ready to accept input
  - `"processing"`: LLM generating response or executing tools
  - `"speaking"`: Audio output is playing
- `needs_wake_word` (boolean): Whether voice input requires wake word detection

**Client Behavior**:
- Poll this endpoint on startup to initialize UI state
- Use SSE stream for real-time state updates (preferred)
- Can poll periodically if SSE connection fails

**Example** (Python):
```python
response = requests.get(f"{BASE_URL}/status")
data = response.json()

if data["state"] == "idle":
    enable_input_field()
elif data["state"] == "processing":
    show_loading_indicator()
elif data["state"] == "speaking":
    show_speaking_indicator()
```

---

## 3. Server-Sent Events (SSE) Stream

### 3.1 Connection
Establish persistent SSE connection for real-time updates.

**Endpoint**: `GET /stream`

**Response**: SSE stream (text/event-stream)

**Client Behavior**:
- Connect on startup
- Reconnect automatically on disconnect
- Handle two event types: `state` and `chunk`

**Example** (Python with `sseclient-py`):
```python
from sseclient import SSEClient

messages = SSEClient(f"{BASE_URL}/stream")

for msg in messages:
    if msg.event == "state":
        handle_state_change(msg.data)
    elif msg.event == "chunk":
        handle_response_chunk(msg.data)
```

---

### 3.2 Event Types

#### State Change Event
Sent when system transitions between states.

**Format**:
```
event: state
data: processing
```

**Possible Values**:
- `idle`: System ready for input
- `processing`: System generating response
- `speaking`: Audio output playing

**Client Behavior**:
- Update UI state indicators
- Enable/disable input based on state
- `idle`: Enable input field
- `processing`: Show loading/thinking indicator, disable input
- `speaking`: Show speaking indicator, enable input for interrupts

---

#### Response Chunk Event
Sent when LLM generates a response chunk.

**Format**:
```
event: chunk
data: Here is the answer to your question.
```

**Data**: String containing response text (complete sentences or sentence groups)

**Client Behavior**:
- Append chunk to response display area
- Auto-scroll to show latest chunk
- Clear response area on new input submission

---

## 4. Client State Management

### 4.1 Recommended State Variables

Clients should track:
```python
class ClientState:
    server_state: str = "idle"        # idle, processing, speaking
    response_text: str = ""           # Accumulated response
    input_enabled: bool = True        # Whether input is accepted
    last_input: str = ""              # For retry on 423
```

### 4.2 State Transition Handling

**On state change to `idle`**:
- Enable input field
- Clear loading indicators
- Allow new input submission

**On state change to `processing`**:
- Show loading/thinking indicator
- Disable input field (or allow for interrupt)
- Clear previous response

**On state change to `speaking`**:
- Show speaking indicator
- Keep input enabled (allows interrupts)
- Continue displaying response

---

## 5. Interaction Flows

### 5.1 Normal Input Flow

```
1. User types text in input field
2. Client: POST /input with text
3. Server: Returns 200 (accepted)
4. Client: Clears input, shows loading
5. SSE: Receives "state: processing"
6. Client: Updates UI to show processing
7. SSE: Receives "chunk: ..." events
8. Client: Appends chunks to display
9. SSE: Receives "state: speaking"
10. Client: Shows speaking indicator
11. SSE: Receives "state: idle"
12. Client: Re-enables input, conversation complete
```

---

### 5.2 Busy/Retry Flow

```
1. User types text while system is processing
2. Client: POST /input with text
3. Server: Returns 423 (Locked)
4. Client: Shows "busy" feedback (flash input red, show message)
5. Client: Retains user's text
6. Optional: Client monitors SSE for "state: idle"
7. Optional: Client shows retry button or auto-retries
8. User: Clicks retry or waits for idle
9. Client: Resubmits POST /input
```

---

### 5.3 Interrupt Flow (During Speaking)

```
1. System is in "speaking" state
2. User types new input while speaking
3. Client: POST /input with new text
4. Server: Returns 200, stops audio, interrupts processing
5. SSE: Receives "state: processing"
6. Client: Clears old response, shows processing
7. [Normal flow continues from step 7]
```

---

## 6. Client Structure Template

### 6.1 Recommended Directory Layout

```
src/clients/<clientname>/
├── __init__.py
├── main.py              # Entry point
├── client.py            # API communication logic
├── ui.py                # UI/display logic
└── config.py            # Configuration
```

### 6.2 API Client Component

Minimal interface for server communication:

```python
# src/clients/<clientname>/client.py

import requests
from sseclient import SSEClient
from typing import Callable, Optional

class MiyoriClient:
    def __init__(self, base_url: str = "http://127.0.0.1:8000"):
        self.base_url = base_url
    
    def submit_input(self, text: str) -> dict:
        """Submit input to server. Returns response dict or raises exception."""
        response = requests.post(
            f"{self.base_url}/input",
            json={"text": text, "source": "text"}
        )
        response.raise_for_status()  # Raises on 423 or other errors
        return response.json()
    
    def get_status(self) -> dict:
        """Get current server status."""
        response = requests.get(f"{self.base_url}/status")
        response.raise_for_status()
        return response.json()
    
    def stream_events(self, 
                     on_state: Callable[[str], None],
                     on_chunk: Callable[[str], None]):
        """
        Connect to SSE stream and handle events.
        Blocks until connection closes.
        """
        messages = SSEClient(f"{self.base_url}/stream")
        
        for msg in messages:
            if msg.event == "state":
                on_state(msg.data)
            elif msg.event == "chunk":
                on_chunk(msg.data)
```

---

### 6.3 UI Component (Terminal Example)

```python
# src/clients/terminal/ui.py

class TerminalUI:
    def __init__(self, client: MiyoriClient):
        self.client = client
        self.current_state = "idle"
    
    def handle_state_change(self, state: str):
        self.current_state = state
        if state == "idle":
            print("\n[Ready]")
        elif state == "processing":
            print("\n[Thinking...]")
        elif state == "speaking":
            print("\n[Speaking...]")
    
    def handle_chunk(self, chunk: str):
        print(chunk, end=" ", flush=True)
    
    def run(self):
        # Start SSE stream in background thread
        import threading
        stream_thread = threading.Thread(
            target=self.client.stream_events,
            args=(self.handle_state_change, self.handle_chunk),
            daemon=True
        )
        stream_thread.start()
        
        # Main input loop
        while True:
            try:
                user_input = input("\n> ")
                
                if not user_input.strip():
                    continue
                
                try:
                    self.client.submit_input(user_input)
                except requests.exceptions.HTTPError as e:
                    if e.response.status_code == 423:
                        print("[System busy, try again]")
                    else:
                        raise
            except KeyboardInterrupt:
                break
```

---

## 7. Error Handling

### 7.1 HTTP Errors

| Status Code | Meaning | Client Action |
|-------------|---------|---------------|
| 200 | Success | Continue normally |
| 423 | System busy | Show feedback, allow retry |
| 500 | Server error | Show error, suggest restart |
| Connection refused | Server not running | Show connection error |

### 7.2 SSE Connection Issues

**Connection Lost**:
- Automatically reconnect with exponential backoff
- Show connection status to user
- Queue input submissions until reconnected

**Example Reconnect Logic**:
```python
import time

def connect_with_retry(url: str, max_retries: int = 5):
    for attempt in range(max_retries):
        try:
            return SSEClient(url)
        except Exception as e:
            wait_time = 2 ** attempt
            print(f"Connection failed, retrying in {wait_time}s...")
            time.sleep(wait_time)
    raise Exception("Failed to connect after retries")
```

---

## 8. Special Commands

Clients should be aware that certain text inputs trigger special behaviors:

### 8.1 Sleep Command
**Input**: Text containing `"go to sleep"` (case-insensitive)
**Behavior**: System responds with "ok goodnight" and resets interaction timer
**Client Action**: Can show special feedback, but no different handling required

### 8.2 Exit Commands
**Input**: Words `"exit"` or `"goodbye"` (case-insensitive, as separate words)
**Behavior**: System responds with "Goodbye!" and may initiate shutdown
**Client Action**: May close client or wait for connection loss

---

## 9. Testing Your Client

### 9.1 Manual Test Scenarios

1. **Basic Input**: Submit simple text, verify response appears
2. **Busy State**: Submit input while processing, verify 423 response
3. **Interrupt**: Submit input during speaking state, verify old response stops
4. **Reconnect**: Kill server, restart, verify client reconnects
5. **Long Response**: Submit complex query, verify all chunks appear
6. **Rapid Input**: Submit multiple inputs quickly, verify proper queueing/rejection

### 9.2 Mock Server for Testing

For client development without running full server:

```python
# test_mock_server.py
from fastapi import FastAPI
import asyncio

app = FastAPI()

@app.post("/input")
async def mock_input(request: dict):
    return {"status": "accepted", "message": "Mock processing"}

@app.get("/status")
async def mock_status():
    return {"state": "idle", "needs_wake_word": False}

@app.get("/stream")
async def mock_stream():
    async def event_generator():
        yield {"event": "state", "data": "processing"}
        await asyncio.sleep(1)
        yield {"event": "chunk", "data": "Mock response text"}
        await asyncio.sleep(1)
        yield {"event": "state", "data": "idle"}
    
    return EventSourceResponse(event_generator())
```

---

## 10. Dependencies

### Recommended Python Packages

```toml
# For clients/terminal/pyproject.toml or requirements.txt
requests >= 2.31.0
sseclient-py >= 1.8.0
```

### Optional Packages

- **Rich**: Terminal formatting and progress indicators
- **Textual**: TUI framework for advanced terminal clients
- **PyQt6/PySide6**: GUI frameworks
- **asyncio + aiohttp**: For async clients

---

## 11. Example: Minimal Terminal Client

Complete working example:

```python
# src/clients/terminal/main.py

import requests
from sseclient import SSEClient
import threading
import sys

BASE_URL = "http://127.0.0.1:8000"

def stream_listener():
    """Background thread for SSE events."""
    try:
        messages = SSEClient(f"{BASE_URL}/stream")
        for msg in messages:
            if msg.event == "state":
                state = msg.data
                if state == "processing":
                    print("\n[Thinking...]", end=" ")
                elif state == "idle":
                    print("\n[Ready]")
            elif msg.event == "chunk":
                print(msg.data, end=" ", flush=True)
    except Exception as e:
        print(f"\n[Connection lost: {e}]")

def main():
    print("Miyori Terminal Client")
    print("Connecting to server...")
    
    # Start SSE listener
    thread = threading.Thread(target=stream_listener, daemon=True)
    thread.start()
    
    # Main input loop
    while True:
        try:
            user_input = input("\n> ")
            
            if not user_input.strip():
                continue
            
            response = requests.post(
                f"{BASE_URL}/input",
                json={"text": user_input, "source": "text"}
            )
            
            if response.status_code == 423:
                print("[System busy, try again]")
            elif response.status_code != 200:
                print(f"[Error: {response.status_code}]")
                
        except KeyboardInterrupt:
            print("\nGoodbye!")
            sys.exit(0)
        except Exception as e:
            print(f"[Error: {e}]")

if __name__ == "__main__":
    main()
```

Run with: `python src/clients/terminal/main.py`

---

## 12. Quick Reference

### Essential Endpoints
```
POST /input      - Submit text input
GET  /status     - Query system state
GET  /stream     - SSE event stream
```

### Essential Events
```
state: idle|processing|speaking
chunk: <response text>
```

### Essential Response Codes
```
200 - Success
423 - System busy (retry)
```

### Client Checklist
- [ ] Connect to SSE stream on startup
- [ ] Handle state changes (idle, processing, speaking)
- [ ] Handle response chunks
- [ ] Submit input via POST /input
- [ ] Handle 423 (busy) responses gracefully
- [ ] Auto-reconnect on SSE disconnect
- [ ] Clear response display on new input
- [ ] Show appropriate loading/speaking indicators