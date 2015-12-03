# Stream Data API Docs

Lists all the endpoints used for pulling data from a specific twitch channel.

------------------------------------------------------
## Endpoints

### /api/{channelName}
Returns general information(if any) about the chat.
@param channelName The channel name. 
#### Response
http://server.com/api/curvyllama
___no response___

### /api/chat/{channelName}
Returns a list of custom commands available in the chat.

@param channelName The channel name. 
#### Response
Example: 
http://server.com/api/curvyllama/commands
```json
{
  "commandCount": 2, 
  "commands": [
    {
      "command": "!testcommand1",
      "creator": "exampleusername1",
      "response": "Example string response for command",
      "time": "Tue, 01 Dec 2015 02:07:10 GMT",
      "timesUsed": 1,
      "userLevel": "reg"
    },
    {
      "command": "!testcommand2",
      "creator": "exampleusername2",
      "response": "Another example string response",
      "time": "Tue, 01 Dec 2015 02:05:06 GMT",
      "timesUsed": 2,
      "userLevel": "mod"
    }
  ]
}
```
### /api/chat/{channelName}
Returns all chat data for the channel

@param channelName The channel name. 
#### Response
Example:
http://server.com/api/curvyllama/chat
```json
{
  "messageCount": 2, 
  "messages": [
    {
      "message": "This is an example chat message response",
      "time": "Tue, 01 Dec 2015 09:08:46 GMT",
      "author": "exampleusername1"
    },
    {
      "message": "This is a subsequent message in descending order",
      "time": "Tue, 01 Dec 2015 09:07:55 GMT",
      "author": "exampleusername2"
    }
  ]
}
```

### /api/chat/{channelName}/{username}
Returns all chat messages for a specific author

@param channelName The channel name. 

@param username The name of the author to filter the chats from 
#### Response
Example:
http://server.com/api/curvyllama/singlerider
```json
{
  "messageCount": 2, 
  "messages": [
    {
      "message": "This is an example chat message response",
      "time": "Tue, 01 Dec 2015 09:08:46 GMT"
    },
    {
      "message": "This is a subsequent message in descending order",
      "time": "Tue, 01 Dec 2015 09:07:55 GMT"
    }
  ]
}
```

### /api/points/{username}
Returns the amount of points a user has and their time in chat

@param username the user to check the points of
Example:
http://server.com/api/points/singlerider
```json
{
  "points": {
    "donationPoints": 17030,
    "timeInChat": 390,
    "timePoints": 78,
    "totalPoints": 17420
  }
}
```

### /api/pokemon/{username}
Returns a list of a given user's captured Pokemon

@param username the user to check the party of
#### Response
Example:
http://server.com/api/pokemon/singlerider
```json
{
  "party": [
    {
      "caughtBy": "singlerider",
      "level": 5,
      "nickname": "Scyther",
      "pokemonId": 123,
      "position": 1,
      "sale": {
        "askingPrice": null,
        "forSale": 0
      },
      "trade": {
        "askingLevel": null,
        "askingTrade": null,
        "forTrade": 0
      }
    },
    {
      "caughtBy": "singlerider",
      "level": 28,
      "nickname": "Jolteon",
      "pokemonId": 135,
      "position": 2,
      "sale": {
        "askingPrice": null,
        "forSale": 0
      },
      "trade": {
        "askingLevel": 5,
        "askingTrade": 64,
        "forTrade": 2
      }
    }
  ], 
  "partyCount": 2
}
```

### /api/chatters/{channelName}
Returns an object containing all users currently logged into a channel's chat

@param channelName The channel name.
#### Response
Example:
http://server.com/api/curvyllama/chatters
```json
{
  "_links": {}, 
  "chatter_count": 4, 
  "chatters": {
    "admins": [], 
    "global_mods": [], 
    "moderators": [
      "moderatorname1", 
      "moderatorname2"
    ], 
    "staff": [], 
    "viewers": [
      "1o1canadian", 
      "agentjesse"
    ]
  }
}
```