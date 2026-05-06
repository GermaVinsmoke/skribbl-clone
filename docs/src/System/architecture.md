# System Architecture

This document defines the high-level architecture of the system, including core components, responsibilities, and interactions.

The system follows a **server-authoritative realtime architecture** where the server owns all game state and enforces all rules.

## 1. Architectural Principles

- Server is the single source of truth
- Clients send intent, not state
- Realtime communication via WebSockets
- Stateless clients (as much as possible)
- Modular monolith (initially)
- In-memory state for active rooms

## 2. High-Level Components

### 2.1 Frontend Client
- Renders UI (canvas, chat, leaderboard)
- Sends user actions (draw, guess, join, leave)
- Maintains minimal local state

### 2.2 Realtime Gateway (WebSocket Layer)
- Manages WebSocket connections
- Handles incoming events from clients
- Routes events to appropriate services
- Maintains mapping between socketId and sessionId

### 2.3 Room Service ⭐
- Core of the system
- Manages room lifecycle
- Maintains in-memory room state
- Handles:
  - player join/leave
  - host assignment
  - turn progression
  - scoring
  - state transitions

### 2.4 Game Engine (Turn Manager)
- Controls turn lifecycle
- Handles:
  - word selection phase
  - active_turn phase
  - turn end conditions
- Emits events for state changes

### 2.5 Session Manager
- Manages player sessions
- Generates and validates `sessionId`
- Handles reconnect logic
- Maps:
  - sessionId → member
  - member → room

### 2.6 Persistence Layer (Minimal)
- Stores only necessary data:
  - word lists
  - optional analytics
- Active game state is NOT persisted

### 2.7 Observability Layer
- Logs events and errors
- Tracks metrics:
  - active users
  - active rooms
  - reconnect success rate
  - latency

## 3. Data Flow

### 3.1 Client → Server

Examples:
- join_room
- leave_room
- start_game
- select_word
- draw_event
- submit_guess

Flow:

Client → WebSocket → Gateway → Room Service → Game Engine

### 3.2 Server → Client

Examples:
- room_joined
- member_joined
- member_left
- host_changed
- turn_started
- state_snapshot
- guess_result

Flow:

Game Engine / Room Service → Gateway → Clients

## 4. State Ownership

- Room state → owned by Room Service
- Turn state → owned by Game Engine
- Member state → owned by Session Manager
- Client has no authority over state

## 5. Realtime Communication Model

- WebSocket is used for all realtime events
- Each client maintains a persistent connection
- Server broadcasts state updates to all clients in a room

### Message Types

Client → Server:
- actions (intent)

Server → Client:
- events (state updates)

## 6. Scaling Strategy (Initial → Future)

### Initial (Single Node)
- All services run in one process
- In-memory state
- Suitable for dev and small scale

### Future Scaling
- Introduce distributed room service
- Use Redis or similar for shared state (if needed)
- Sticky sessions for WebSocket routing

## 7. Failure Handling Strategy

- Socket disconnect → handled by Session Manager
- Drawer disconnect → handled by Game Engine
- Invalid actions → filtered by Room Service
- Late events → ignored based on state

## 8. Security and Validation

- All actions validated server-side
- Clients cannot:
  - modify score
  - change turn
  - impersonate others

## 9. Extensibility

This architecture supports:
- other multiplayer games
- collaborative tools (whiteboards, etc.)
- simulation systems

Reusable components:
- Realtime Gateway
- Session Manager
- Room Service
- Event-driven state machine

## 10. High-Level Diagram

```mermaid
flowchart TD
    A[Client] --> B[WebSocket Gateway]
    B --> C[Room Service]
    C --> D[Game Engine]
    C --> E[Session Manager]
    C --> F[In-Memory State]
    D --> B
    C --> B
```