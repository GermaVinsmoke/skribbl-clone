# State Machine Design
This document defines the state machines for the core entities in the system. It ensures deterministic behavior, clear transitions, and predictable handling of real-time events.

## 1. Overview
The system is modeled using state machines to:
- ensure correctness in real-time interactions
- prevent invalid transitions
- simplify reasoning about edge cases

This document defines state machines for:
- Room
- Member (Player)
- Turn / Round

## 2. Core Entities

### Room
Represents a game session where players join and play.

### Member
Represents a player inside a room.

### Turn / Round
Represents the lifecycle of a single drawing turn within a round.

## 3. Room State Machine

### 3.1 States

```
waiting → starting → active → finishing → empty_grace → disposed
```

### 3.2 State Definitions

#### waiting
- Room exists but game has not started
- Players can join/leave
- Host can configure settings

#### starting
- Game is initializing
- Player order is fixed

#### active
- Game is in progress
- Turns and rounds are being executed

#### finishing
- All rounds completed
- Final leaderboard being prepared

#### empty_grace
- No players in room
- Waiting for possible reconnects

#### disposed
- Room is destroyed
- No further actions allowed

### 3.3 Transitions

- waiting → starting (host starts game or auto-start condition met)
- starting → active (first round begins)
- active → finishing (all rounds completed)
- finishing → waiting (new game starts)
- waiting → empty_grace (all players leave)
- active → empty_grace (all players leave)
- empty_grace → disposed (grace timeout expires)

### 3.5 Host Transfer Behavior
- The room must always have exactly one host (if not empty)
- If the host leaves or disconnects:
  - Ownership is transferred immediately
  - The next host is selected based on join order (earliest remaining player)
- Host transfer does not wait for reconnection

### 3.4 Room Invariants

- Room must not exceed maximum player capacity
- Active room must have at least one player
- Disposed room cannot accept new players
- A valid room always has exactly one host (if not empty)
- Exactly one active turn exists per room at any time

## 4. Member State Machine

### 4.1 States

```
connected → temporarily_disconnected → connected
connected → left
temporarily_disconnected → left
```

### 4.2 State Definitions

#### connected
- Player is actively connected via socket
- Can perform all valid actions

#### temporarily_disconnected
- Socket connection lost
- State is preserved temporarily

#### reconnecting
- Player is attempting to restore session

#### left
- Player has exited or session expired
- Cannot rejoin using previous session

### 4.3 Transitions

- connected → temporarily_disconnected (socket disconnect)
- temporarily_disconnected → connected (reconnect success)
- temporarily_disconnected → left (reconnect timeout)
- connected → left (player leaves intentionally)

### 4.4 Member Invariants

- A member belongs to exactly one room at a time
- Only one active connection per member session
- Disconnected members cannot perform actions

### 4.5 Reconnect Session Model
- Each player is assigned a sessionId when joining a room
- sessionId is used to restore identity across reconnects
- Socket connections are ephemeral and not used for identity
- On reconnect:
  - Client provides sessionId
  - If valid and within timeout → restore state
  - Else → treat as new player

## 5. Turn / Round State Machine

### 5.1 States

```
word_selection → active_turn → ended
```

### 5.2 State Definitions

#### word_selection
- Drawer selects a word from given options

#### active_turn
- Combines drawing and guessing phases
- Drawer draws while guessers submit guesses concurrently

#### ended
- Turn has completed
- No further inputs accepted

### 5.3 Transitions

- word_selection → active_turn (word selected or auto-assigned)
- active_turn → ended (timer expires OR all guessers correct OR drawer disconnects)
- ended → word_selection (next player turn begins)

### 5.4 Turn Invariants

- Exactly one drawer exists at any time
- Only guessers can submit guesses
- Only drawer can send drawing events
- No inputs are accepted after turn ends

## 6. Cross-Entity Interactions

- Disconnected drawer → turn transitions immediately to ended
- Disconnected guesser → no impact on current turn
- Disconnected next drawer → skipped in turn order
- Empty room → room transitions to empty_grace
- Reconnect (guesser) → resumes participation in current turn
- Reconnect (drawer) → does not resume skipped turn
- Late join → affects next round only
- Host disconnect → triggers immediate host transfer

## 7. Event Triggers

- join_room → Room, Member (add player, may be spectator)
- leave_room → Room, Member (remove player, may trigger host transfer)
- start_game → Room (waiting → starting)
- select_word → Turn (word_selection → active_turn)
- draw_event → Turn (affects active_turn rendering)
- submit_guess → Turn (affects guessing logic)
- turn_timeout → Turn (active_turn → ended)
- disconnect → Member (connected → temporarily_disconnected)
- reconnect → Member (temporarily_disconnected → connected)
- all_players_left → Room (→ empty_grace)

## 8. Failure and Recovery Paths

- Drawer disconnect → turn ends immediately
- Guesser disconnect → no impact on turn
- Reconnect within timeout → state restored
- Reconnect after timeout → treated as new player
- If next drawer is disconnected → skip player
- Empty room → enters empty_grace

## 9. Diagrams

### Room State Diagram

```mermaid
stateDiagram-v2
    waiting --> starting
    starting --> active
    active --> finishing
    finishing --> waiting
    waiting --> empty_grace
    active --> empty_grace
    empty_grace --> disposed
```

### Member State Diagram

```mermaid
stateDiagram-v2
    connected --> temporarily_disconnected
    temporarily_disconnected --> connected
    temporarily_disconnected --> left
    connected --> left
```

### Turn State Diagram

```mermaid
stateDiagram-v2
    word_selection --> active_turn
    active_turn --> ended
    ended --> word_selection
```