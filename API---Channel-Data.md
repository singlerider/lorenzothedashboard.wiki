# Stream Data API Docs

Lists all the endpoints used for pulling data from a specific twitch channel.

------------------------------------------------------
## Endpoints

### /api/{channelName}
Returns general information(if any) about the chat.
@param channelName The channel name. 
#### Response
___no response___

### /api/{channelName}/commands
Returns a list of custom commands available in the chat.
@param channelName The channel name. 
#### Response
Example: 
```json
[
 {
   'command': '!commandName',
   'creator': 'username',
   'userLevel': 'MOD|STAND',
   'time': 1449032547,
   'response': '{} is definitely not passive-aggressively waiting in TeamSpeak Keepo',
   'timesUsed': 243
 }
]
```
### /api/{channelName}/chat
Returns all chat data for the channel
@param channelName The channel name. 
#### Response
Example 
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