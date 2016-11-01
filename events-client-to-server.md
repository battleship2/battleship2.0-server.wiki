# Events from client to server :

## All events
- `create game`
- `join game`
- `leave game`
- `list games`
- `ready`
- `place ships`
- `play turn`
- `message`

## Events
### `create game`
- **description:** Used when the client wants to create a new game. If the client is already in a game, the creation will be denied.
- **parameters:**
```js
{
    "name" : "string", // the name of the game
    "maxPlayers" : "integer", // the number max of player
    "password" : "string" // [OPTIONAL] if not empty, the game will take that has password
}
```
- **possible response:**
  - `game created`: Once the server successfully create the room.
  - `error`: When the player is already in a room.

***

### `join game`
- **description:** Used when the client wants to join a game.
- **parameters:**
```js
{
    "gameId" : "string", // The id of the game the client wants to join in. The game id can be found with the request `game lists`
    "password" : "string" // [OPTIONAL] not required if the game isn't password-protected
}
```
- **possible response:**
  - `new player`: The client successfully join the game.
  - `refused`: The game refused the client.
  - `error`: The parameter `gameId` was missing from the request, or the submitted `password` is incorrect

***

### `leave game`
- **description:** Used when the client wants to leave the game it's currently in.
- **parameters:** *(no parameters)*
- **possible response:**
  - `game left`: Other clients from the game will be notified a client has left.
  - `error`: The client was not in any game.

***

### `list games`
- **description:** Used when the client wants to have the list of all the available game
- **parameters:** *(no parameters)* `TODO`: add filters (no password/name/nbr of players…)
- **possible response:**
  - `list games`: The full list of games currently waiting for players.

***

### `ready`
- **description:** Used when the game started. Set the status of the player, when all the players are ready, the game starts.
- **example:**
```js
socket.emit('ready', true);
socket.emit('ready', false);
```
- **parameters:**
  - `ready:` (boolean) The state of the player
- **possible response:**
  - `player ready`: All players in a game are notified on a player's state.

***

### `place ships`
- **description:** Used when the player wants to set is ships.
- **parameters and example:**
```js
var ship1 = {
    "x" : 4, // the position X of the ship on the board
    "y" : 1, // the position Y of the ship on the board
    "width" : 1, // the dimension of the ship in the X axis
    "height" : 4, // the dimension of the ship in the Y axis
    "type" : "battleship" // the type of the ship (`destroyer`, `carrier`, `battleship`, `submarine`, `cruiser`)
};
var ship2 = {…};
…
var ships = [ship, ship2, …];
socket.emit('place ships', ships);
```
- **possible response:**
  - `ship placement`: Response of the server, if the answer is `true`, the configuration is valid, otherwise, a message is provided.
  - `error` if the player tries to place the ships when the game state is not `SETTING`

***

### `play turn`
- **description:** Used when the player wants to play is actions.
- **parameters and example:**
```js
var action1 = {
    "x" : 4, // the position X of the action on the board
    "y" : 1, // the position Y of the action on the board
    "type" : "bomb" // the type of the action (at the moment, `bomb` is the only available action)
};
var action2 = {…};
…
var actions = [action1, action2, …];
socket.emit('play turn', actions);
```
- **possible response:**
  - `ship placement`: Response of the server, if the answer is `true`, the player's actions are valid, otherwise, a message is provided.
  - `error` if the player tries to play when the game state is not `PLAYING`

***

### `message`
- **description:** Used when the player wants to send a message. If the player is "in-game", the message will be send to all the player present in the game. If the player is not in a game, the message will be send to all player present in the "lobby".
- **parameters:**
```js
{
    "message" : "string"
}
```
- **possible response:**
  - `message`: