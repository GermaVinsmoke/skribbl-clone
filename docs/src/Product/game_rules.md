### 1. Game Overview

A multiplayer drawing and guessing game where players take turns drawing a word while others try to guess it. Players earn points based on correct guesses and timing. After multiple rounds, the player with the highest score wins.

A game session follows this general flow:

1. A host creates a room (public or private).
2. Players join the room by entering a username and selecting an avatar.
3. The game starts either automatically (public) or manually by the host (private).
4. The game progresses through multiple rounds.
5. In each round:
    * Every active player gets one turn to draw.
    * The drawing order is determined by the order in which players joined the room.
    * One player becomes the drawer for their turn.
    * The drawer selects a word and draws it.
    * Other players submit guesses.
6. Players earn points based on correct guesses and timing.
    * Guessers earn points for correct answers, with higher points for faster guesses.
    * The drawer also earns points based on how many players correctly guess the word.
    * If no players are able to guess the word, the drawer receives minimal or no points.
7. After all rounds are completed, a leaderboard is displayed.
8. The host can choose to start a new game or update game settings.

**Public Rooms**

* Players can join public rooms via a “Join Game” action.
* Players are automatically assigned to an available public room.
* If a player joins while a game is already in progress:
    * They will join as a spectator.
    * They become an active player from the next round.
* If the game is in its final round, the player joins the next new game.
* Public rooms run continuously with new games starting after each game ends.

**Private Rooms**

* Players join using a room link or room code shared by the host.
* All players enter a lobby before the game starts.
* The host manually starts the game.
* If a player joins late or reconnects:
    * They follow the same behavior as public rooms (spectator → next round participation).

#### High level game flow

```mermaid
flowchart TD
    A["Create / Join Room"] --> B["Lobby for Private Rooms / Auto-Join for Public Rooms"]
    B --> C["Game Start"]

    C --> D["Round Loop Begins"]

    D --> E["Select Drawer"]
    E --> F["Word Selection"]
    F --> G["Drawing Phase"]
    G --> H["Guessing Phase"]
    H --> I["Round End"]

    I --> J{"More Rounds?"}

    J -- "Yes" --> D
    J -- "No" --> K["Game End / Leaderboard"]

    K --> L["New Game / Exit"]
```

### 2. Game Configuration

Game configuration is controlled by the host and applies to the current game session within a room. These settings can only be updated before the game starts.

* Number of rounds per game (min 2, max 5)
* Drawing time per turn in seconds (min 60, max 120)
* Maximum players per room (10)
* Minimum players required to start the game (3)
* Number of word options presented to the drawer (3)

### 3. Player Roles

The game consists of three types of participants at any given time:

* **Drawer**
  - The player whose turn it is to draw.
  - Selects a word from given options and draws it on the canvas.
  - Earns points based on how many players correctly guess the word.
  - Can see all guesses submitted by players.

* **Guessers**
  - All active players except the current drawer.
  - Submit guesses via the chat based on the drawing.
  - Earn points for correct guesses, with higher points for faster responses.
  - Once a guesser answers correctly, they cannot submit further guesses in that turn.

* **Spectators (if any)**
  - Players who join while a round is already in progress.
  - Cannot participate in the current turn.
  - Become active guessers starting from the next turn.
  - Become eligible for both guessing and drawing from the next round.
  - This avoids disrupting the current drawing order while still allowing faster participation.

### 4. Round Lifecycle

A round represents a full cycle where every active player gets exactly one turn to draw.
Each round follows a strict sequence of phases:

#### 4.1 Round Start
- A round begins after the previous round ends or when the game starts.
- All active players are arranged in a fixed drawing order based on their join order.
- Players who joined during the previous round are added to the drawing order starting from the next round.

#### 4.2 Drawer Selection
- The next player in the drawing order becomes the drawer.
- Only one drawer exists at any time.

#### 4.3 Word Selection Phase
- The drawer is presented with a fixed number of word options (based on configuration).
- The drawer selects one word within a limited time.
- If the drawer does not select a word within the time limit, a word is automatically assigned.

#### 4.4 Drawing Phase
- The drawer starts drawing the selected word on the canvas.
- All guessers can see the drawing in real time.
- The drawing phase runs for a fixed duration (based on configuration).

#### 4.5 Guessing Phase
- Guessers submit guesses via the chat.
- The hint system is applied during this phase (see Section 8: Hints System).
- If a guess is correct:
  - The guesser earns points.
  - The guesser can no longer submit further guesses in that turn.
- If a guess is close to the correct answer:
  - A message is shown to all players: "<guess-word> is close to the answer!"
- The drawer can see all guesses.

#### 4.6 Turn End
A drawing turn ends when one of the following conditions is met:
- The timer expires.
- All guessers have guessed the word correctly.
- Post-turn actions (word reveal, scoring) are handled as defined in Section 9.

#### 4.7 Next Turn Transition
- The next player in the drawing order becomes the drawer.
- Steps 4.3 to 4.6 repeat for the next turn.

#### 4.8 Round End
- A round ends when all players in the drawing order have completed their turn.

#### 4.9 Transition to Next Round
- If more rounds remain:
  - A new round begins.
  - The drawing order is recalculated (including newly joined players).
- If all rounds are complete:
  - The game ends and the final leaderboard is displayed.

### 5. Drawer Behavior
The drawer is the player currently responsible for drawing the selected word for others to guess.

#### 5.1 Selection of Drawer
- The drawer is selected based on the predefined drawing order for the round.
- Only one player can be the drawer at any given time.

#### 5.2 Word Options
- The drawer is presented with a fixed number of word options (as defined in game configuration).
- The drawer must select one word from the given options.

#### 5.3 Time Limit for Word Selection
- The drawer has a limited time to choose a word.
- If the drawer does not select a word within the given time:
  - A word is automatically assigned by the system.

#### 5.4 Drawing Permissions
- The drawer can draw on the canvas during their turn.
- The drawer cannot submit guesses.
- Only the drawer can send drawing events during their turn.
- Drawing events from non-drawer clients are ignored by the server.

#### 5.5 Visibility Rules
- The drawer can see:
  - The selected word.
  - All guesses submitted by players.
- The drawer cannot see how close a guess is indicated to other players (if implemented differently later).

#### 5.6 Scoring Behavior
- The drawer earns points based on how many players correctly guess the word.
- Higher number of correct guesses results in higher points for the drawer.
- If no players guess the word correctly, the drawer receives minimal or no points.

#### 5.7 Disconnection Handling
- Disconnection behavior is defined in Section 14 (Disconnection During Game).

#### 5.8 Turn Completion
- The drawer’s turn ends when:
  - The timer expires, or
  - All guessers have guessed correctly.
- After the turn ends, control is passed to the next player in the drawing order.


### 6. Guessing Rules
Guessing rules define how players submit guesses, how guesses are validated, and how the system responds to them.

#### 6.1 Submitting Guesses
- Guessers submit guesses via the chat interface.
- Each guess is treated as an independent attempt to match the correct word.

#### 6.2 Valid Guess Criteria
- A guess is considered correct if it exactly matches the selected word.
- Matching is case-insensitive.
- Leading and trailing whitespace is ignored.

#### 6.3 Correct Guess Handling
- When a guesser submits a correct guess:
  - The guesser earns points.
  - The guess is marked as correct.
  - The guesser cannot submit further guesses in that turn.
  - The correct guess is hidden and replaced with a message: "<user-name> guessed the word!" to avoid revealing the word directly.

#### 6.4 Incorrect Guess Handling
- If a guess is incorrect:
  - It is displayed in the chat to all players (except when filtered for moderation).
  - No points are awarded.

#### 6.5 Close Guess Handling
- If a guess is similar to the correct word (based on a similarity rule to be defined later):
  - A feedback message is triggered: "<guess-word> is close to the answer!"
  - This message may be shown to all players.

#### 6.6 Duplicate Correct Guesses
- Multiple players can correctly guess the word in the same turn.
- Each correct guesser earns points independently.

#### 6.7 Guessing Limits
- A guesser can continue submitting guesses until:
  - They guess correctly, or
  - The turn ends.

#### 6.8 Invalid Inputs
- Empty guesses are ignored.
- Extremely long inputs or invalid characters may be filtered.

#### 6.9 Anti-Spam Considerations
- Anti-spam and rate limiting are defined in Section 16 (Anti-Spam Rules).

### 7. Scoring System
The scoring system defines how points are awarded to both guessers and the drawer during each turn.

#### 7.1 Guesser Scoring
- Guessers earn points when they correctly guess the word.
- Points awarded are higher for earlier correct guesses.
- Players who guess the word faster receive more points than those who guess later.

#### 7.2 Drawer Scoring
- The drawer earns points based on how many players correctly guess the word.
- More correct guesses result in higher points for the drawer.
- If no players guess the word correctly, the drawer receives minimal or no points.

#### 7.3 Multiple Correct Guesses
- Multiple players can correctly guess the word in the same turn.
- Each guesser is awarded points independently based on their guess timing.

#### 7.4 Time-Based Influence
- The amount of points awarded to guessers depends on how quickly they guess within the turn duration.
- Early guesses yield higher points, while later guesses yield fewer points.

#### 7.5 No Guess Scenario
- If no players guess the word correctly:
  - Guessers receive no points.
  - The drawer receives minimal or no points.

#### 7.6 Score Accumulation
- Points earned in each turn are accumulated across all rounds.
- Final scores are calculated as the total sum of points earned throughout the game.

#### 7.7 Leaderboard Ranking
- Players are ranked based on their total score.
- The player with the highest score ranks first.
- In case of a tie:
  - Players share the same rank position (tie-breaking rules may be defined later).

#### 7.8 Future Extensions
- The scoring system may be extended in the future with:
  - Bonus points for first correct guess.
  - Penalties for incorrect or spam guesses.
  - More complex scoring formulas based on difficulty or word length.


### 8. Hints System (if any)
The hint system provides progressive assistance to guessers during the drawing phase to maintain engagement and balance difficulty.

#### 8.1 Initial Hint State
- At the start of each turn, the word is represented as underscores.
- Each character in the word is replaced with an underscore.
  - Example: "apple" → "_ _ _ _ _"

#### 8.2 Progressive Hint Reveal
- As time progresses during the turn, characters from the word are gradually revealed.
- Revealed characters appear in their correct positions.
- The number of revealed characters increases over time.

#### 8.3 Hint Timing Strategy
- Hints are revealed at specific intervals during the turn.
- The timing and frequency of hints are determined dynamically based on:
  - Total duration of the turn
  - Length of the word (number of characters)
- A formula-based approach may be used to calculate when each hint appears.

#### 8.4 Hint Limits
- Not all characters are revealed before the turn ends.
- A minimum number of characters remain hidden to preserve challenge.

#### 8.5 Multi-Word Support
- For words consisting of multiple words:
  - Spaces between words are visible from the start.
  - Each word is masked independently using underscores.

#### 8.6 Visibility Rules
- Hints are visible to all guessers.
- The drawer always sees the full word and does not rely on hints.

### 9. Round End Conditions

The end of a turn (drawing round for a single player) is determined by specific conditions to ensure consistent gameplay flow.

#### 9.1 Timer Expiry
- Each turn has a fixed duration.
- When the timer reaches zero:
  - The turn ends immediately.

#### 9.2 All Players Guessed Correctly
- If all active guessers correctly guess the word before the timer expires:
  - The turn ends early.


#### 9.5 Post-Turn Actions
After a turn ends:
- The correct word is revealed.
- Points are calculated and assigned to guessers and the drawer.
- The system transitions to the next turn.

#### 9.6 Round Completion Check
- After each turn, the system checks whether all players have completed their drawing turn.
- If yes:
  - The round ends.
  - The system proceeds to the next round or ends the game if all rounds are completed.

### 10. Game End Conditions
Game end conditions define when the entire game session concludes and what actions follow.

#### 10.1 All Rounds Completed
- The primary condition for game completion is when all configured rounds have been played.
- After the final round ends:
  - No further turns are scheduled.
  - The game transitions to the final results state.

#### 10.2 Early Termination (Optional)
- The game may end early under specific conditions (to be finalized later), such as:
  - Insufficient active players remaining.
  - Manual termination by the host.
- When early termination occurs:
  - The game ends immediately.
  - Current scores are used to determine final rankings.

#### 10.3 Post-Game Actions
After the game ends:
- Final scores are calculated and frozen.
- A leaderboard is displayed showing player rankings.
- The correct word for the final turn is revealed (if not already revealed).

#### 10.4 Leaderboard Display
- Players are ranked based on total accumulated score.
- The top players (e.g., top 3) are highlighted.
- Ties are handled as defined in the scoring system.

#### 10.5 Room Continuation Behavior
- After the game ends, the room remains active.
- Players can choose to:
  - Start a new game (with same or updated configuration), or
  - Leave the room.

#### 10.6 Reset for New Game
- When a new game starts:
  - Scores are reset to zero.
  - A new drawing order is generated (including current active players).
  - Late-joined players are fully included from the start of the new game.

### 11. Leaderboard Rules
The leaderboard defines how players are ranked and what information is displayed at the end of the game.

#### 11.1 Ranking Criteria
- Players are ranked based on their total accumulated score across all rounds.
- Higher score results in a higher rank.

#### 11.2 Tie Handling
- If two or more players have the same score:
  - They share the same rank.
  - Subsequent ranks are adjusted accordingly.
  - Example: If two players tie for first place, both are ranked 1st, and the next player is ranked 3rd.

#### 11.3 Display Information
- The leaderboard displays:
  - Player name
  - Total score
  - Rank position
- The top players (e.g., top 3) are visually highlighted.

#### 11.4 Real-Time Updates (Optional)
- The leaderboard may be updated in real-time during the game to reflect score changes.
- Final rankings are only locked after the game ends.

### 12. Late Join Behavior
Late join behavior defines how players who join during an ongoing game are handled.

#### 12.1 Joining Mid-Game
- Players are allowed to join a room even if a game is already in progress.

#### 12.2 Initial State
- Players who join during an active turn enter the game as spectators.
- They cannot participate in the current turn.

#### 12.3 Transition to Active Participation
- Late-joining players become active guessers starting from the next turn.
- They become eligible for both guessing and drawing from the next round.

#### 12.4 Final Round Handling
- If a player joins during the final round of the game:
  - They remain a spectator until the current game ends.
  - They participate fully in the next game.

#### 12.5 Score Initialization
- Late-joining players start with zero score.
- They only earn points from the moment they become active participants.

### 13. Spectator Rules
Spectator rules define what spectators can see and how they can interact during the game.

#### 13.1 Visibility
- Spectators can see:
  - The drawing in real time
  - Chat messages (including guesses)
  - Hints displayed for the word

#### 13.2 Interaction Restrictions
- Spectators cannot:
  - Submit guesses
  - Earn points
  - Draw on the canvas

#### 13.3 Chat Behavior
- Spectators are not allowed to send chat messages.
- The chat input is disabled for spectators.

#### 13.4 Transition to Player
- Spectators automatically transition to active guessers starting from the next turn.
- They become eligible for drawing in the next round.

#### 13.5 Abuse Prevention
- Spectators cannot see the correct word at any time.
- Since spectators cannot send chat messages, they cannot leak the correct word to active players.

### 14. Disconnection During Game
This section defines how the system handles player disconnections to ensure game continuity and fairness.

#### 14.1 Drawer Disconnection
- If the drawer disconnects during their turn:
  - The current turn ends immediately.
  - The correct word is revealed.
  - No further drawing inputs are accepted.
  - The system proceeds to the next player in the drawing order.

#### 14.2 Guesser Disconnection
- If a guesser disconnects during a turn:
  - They are temporarily marked as disconnected.
  - They cannot submit guesses while disconnected.
  - The turn continues unaffected for other players.

#### 14.3 Reconnection Handling
- If a disconnected player reconnects within a defined time window:
  - They regain their previous state (drawer/guesser/spectator).
  - If reconnecting during the same turn:
    - Guessers can continue guessing.
    - Drawers cannot resume a skipped turn.
- If the reconnection window expires:
  - The player is treated as having left the game.

#### 14.4 Impact on Gameplay
- Disconnections should not pause or block the game.
- The system ensures continuous progression regardless of player connectivity.

### 15. Invalid Actions Handling
This section defines how the system handles actions that violate game rules or expected behavior.

#### 15.1 Unauthorized Drawing
- Drawing inputs from non-drawer players are ignored.
- Only the current drawer is allowed to send drawing events.

#### 15.2 Guessing Violations
- Guesses submitted by:
  - The drawer
  - Spectators
  - Players who have already guessed correctly
  are ignored.

#### 15.3 Post-Turn Actions
- Any guesses or drawing inputs submitted after a turn has ended are ignored.

#### 15.4 Invalid Data
- Inputs that are malformed, excessively large, or contain invalid characters may be rejected.
- The system may sanitize or discard such inputs.

#### 15.5 Duplicate Actions
- Repeated identical actions (e.g., same guess spam) may be ignored or throttled.

#### 15.6 System Enforcement
- All validations are enforced server-side.
- Clients cannot override or bypass these rules.

### 16. Anti-Spam Rules
Anti-spam rules ensure fair gameplay and prevent abuse of the system.

#### 16.1 Guess Rate Limiting
- Guess submissions are rate-limited per player.
- Players cannot send guesses faster than a defined threshold.

#### 16.2 Message Throttling
- Excessive rapid inputs are throttled or ignored.
- The system may temporarily restrict input if limits are exceeded.

#### 16.3 Duplicate Guess Prevention
- Repeated identical guesses within a short time window may be ignored.

#### 16.4 Abuse Detection
- The system may detect abnormal behavior patterns such as:
  - extremely high input frequency
  - repeated invalid actions
- Such behavior may trigger temporary restrictions.

#### 16.5 Fair Play Enforcement
- Anti-spam rules are applied uniformly to all players.
- These rules ensure a balanced and fair experience for all participants.

### 17. Edge Behaviors (Game-Level Only)

This section defines special gameplay scenarios and how the system behaves under uncommon but possible conditions.

#### 17.1 No Correct Guesses
- If no players correctly guess the word during a turn:
  - The turn ends when the timer expires.
  - The correct word is revealed.
  - Guessers receive no points.
  - The drawer receives minimal or no points.

#### 17.2 All Players Guess Early
- If all guessers correctly guess the word before the timer expires:
  - The turn ends immediately.
  - Remaining time is not used.
  - Points are awarded based on guess timing.

#### 17.3 Single Player Remaining
- If only one active player remains in the room:
  - The game cannot continue normally.
  - The game may be paused or ended early (based on system policy).
  - No further rounds are played until additional players join.

#### 17.4 Minimum Player Threshold Violation
- If the number of active players falls below the minimum required during a game:
  - The current turn may complete.
  - The game may end early after the turn.

#### 17.5 Late Join During Turn Transition
- If a player joins exactly during a turn transition:
  - They are treated as joining during an active turn.
  - They enter as a spectator and follow standard late-join behavior.

#### 17.6 Simultaneous Correct Guesses
- If multiple players submit correct guesses at nearly the same time:
  - All valid correct guesses are accepted.
  - Scoring is based on the order of arrival at the server.

#### 17.7 Empty Room Scenario
- If all players leave the room:
  - The room enters an empty state.
  - The game is stopped immediately.
  - The room may be disposed after a defined grace period.

#### 17.8 Rapid Join and Leave Behavior
- If players frequently join and leave in short intervals:
  - The system maintains stable turn order for the current round.
  - Only players present at the start of the round are included in the drawing order.

#### 17.9 Network Delays and Out-of-Order Events
- If guesses or drawing events arrive late due to network delays:
  - The server processes events based on server receive time.
  - Late events after turn end are ignored.

#### 17.10 Duplicate Connections
- If the same player reconnects multiple times:
  - Only the latest connection is treated as active.
  - Previous connections may be invalidated.