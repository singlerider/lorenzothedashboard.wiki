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

### /api/{channelName}/commands
Returns a list of custom commands available in the chat.
@param channelName The channel name. 
#### Response
Example: 
http://server.com/api/curvyllama/commands
```json
{
commands: [
 {
   'command': '!commandName',
   'creator': 'username',
   'userLevel': 'mod|reg',
   'time': "Wed, 02 Dec 2015 05:10:34 GMT",
   'response': '{} is definitely not passive-aggressively waiting in TeamSpeak Keepo',
   'timesUsed': 243
 }
]
}
```
### /api/{channelName}/chat
Returns all chat data for the channel
@param channelName The channel name. 
#### Response
Example:
http://server.com/api/curvyllama/chat
```json
{
  "messages": [
    {
      time: "Wed, 02 Dec 2015 05:10:34 GMT",
      message: "Hey MrZanki lirikWc",
      author: 'singlerider'
    }
   }
```

### /api/{channelName}/chat/{username}
Returns all chat messages for a specific author
@param channelName The channel name. 
@param username The name of the author to filter the chats from 
#### Response
Example:
http://server.com/api/curvyllama/singlerider
```json
{
  "messages": [
    {
      time: "Wed, 02 Dec 2015 05:10:34 GMT",
      message: "Hey MrZanki lirikWc"
    }
   }
```