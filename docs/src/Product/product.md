# Product specification

### What the game is
Skribbl is a multiplayer game in which players can play with their friends or with random online people. Every person gets a chance to draw the word which they receive from the system, others have to guess what word the person is drawing. Based on the correct answer and at what time they answered, they get a score. Users need to guess the word by typing in the chat box. After multiple rounds, the player with the highest score wins the game.
	
### Who can create rooms
Anyone can create the room. It can be either public room or private room. 
	
### How public/private rooms work
Public rooms can be joined by anyone and users are automatically assigned to available rooms. Private rooms can only be joined by those who are having the shareable link or some kind of secret key. 
	
### How invites work
The host of the room can share a link or a secret room code. Users can join the room using either.
	
### Host transfer rules
If the host leaves, ownership is transferred to the oldest active player in the room.
	
### Reconnect rules
If a player disconnects, their state (including score) is preserved for a short period. If they rejoin within that period, they resume from their previous state.
	
### Room disposal rules
The room is disposed when there are no active or reconnect-eligible players remaining
	
### Round lifecycle
The game progresses through multiple rounds. In each round, one player draws a word while others guess. Each player gets a turn to draw based on the number of rounds configured.
	
### Win/scoring logic
Players earn points for correct guesses, with higher points awarded for earlier correct guesses. A leaderboard ranks players, highlighting the top 3 positions (first, second, third).
	
### Anti-spam / anti-cheat basics
Limit frequency of chat messages and guesses per player.
