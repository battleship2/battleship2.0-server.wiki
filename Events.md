# List of events:

## Quick intro:

To send an event to the server, the client needs to connect with it via socket.io:  
````js
var client = io(9001);
client.emit('list games');
client.emit('message', "Hello there!");
```

To receive a particular event from the server:
```js
client.on('nickname', function (nickname) {
    // your code…
});
```

## All events

[From **client** to **server**](https://github.com/battleship2/battleship2.0-server/wiki/events-client-to-server)
- `create game`
- `join game`
- `leave game`
- `list games`
- `ready`
- `place ships`
- `play turn`
- `message`

[From **server** to **client**](https://github.com/battleship2/battleship2.0-server/wiki/events-server-to-client)
- `error`
- `game created`
- `game left`
- `game state`
- `list games`
- `message`
- `new player`
- `new round`
- `nickname`
- `play turn`
- `player left`
- `player ready`
- `players infos`
- `refused`
- `ship placement`
- `turn results`