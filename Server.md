# Server

## Terminology:

- `player`: any socket connected with the server.
- `game`: room where `players` can play together.
- `lobby`: default room, any `player` who hasn't joined a `game` is in the `lobby`.
- `public` & `private`: a `game` is `public` if it has no password, otherwise, it is `private`.

## The server can:

- Accept new `players` and allow them to create/join `games`
- Manage chat between `player` (lobby/in-game)
- Play battleship

## Install & run:

from the root directory type these commands:
```shell
$ gulp deploy
$ node server/server.js
```
the server should be running and listening to port `9001`

## New `player`:

As soon as a `player` connects, the server will send him an unique `nickname`. This `nickname` won't change until the `player` disconnect from the server.

## How `players` can create `games`:

A `player` can create a `game` if he isn't in one already.
To create one, the `player` needs to emit an event `create game` to the server an object with this parameters:
```js
{
    "name" : "string", // the displayed name of the game.
    "maxPlayers" : "integer", // the number of players max (between 2 and 10).
    "password" : "string" // [optional] determines whether the `game` will be `public` or not.
}
```

Once the server has received the request, it will create the new `game` and will automatically send a `game created` event to the `player` with some additional parameters:
```js
{
    "name": "string", // the same name sent by the `player`.
    "id": "integer", // ID of the `game`, other `players` will use it to connect.
    "maxPlayers": "integer", // the number max of player (might have been corrected).
    "password": "boolean" // if the game is private or not.
}
```

## Joining a `game`

To have the list of the current available `game`, a `player` needs to emit a `list games` to the server.
Upon reception of this request, the server will emit back an event `list games` containing the list of available `games`.

The player uses the given `game`'s id to request a connection to a `game`. The connection to the `game` will succeed if all these conditions are fulfilled :
- The `game` didn't already start.
- The number of players in the `game` hasn't reached `maxPlayers`.
- The `game` is `public` or the `game` is `private` and the `player` provided the right `password`.

Once the `player` has join in, the server will send to every `players` of the `game` (including the new one) an event `new player` with:
```js
{
    "id": "string", // socket.io's id.
    "nickname": "string" // the new player's `nickname`.
}
```

## Chat:

A `player` can chat anytime he wants by emitting an event `message` with the message he wants to send.
When a `player` receives a message from other `players` he will receive an event `message` from the server with:
```js
{
    "id": "string", // socket.io's id of the player who send the message.
    "nickname": "string",
    "message": "string" // the message.
}
```

### TODO:
- Whispering to a single or a specific set of `players`.

## [Lists of event messages](https://github.com/battleship2/battleship2.0-server/wiki/Events)