# [All API endpoints can be found here](https://developers.streamelements.com/endpoints)
You are not supposed to run the send message endpoint yourself, please use [the built in](https://github.com/Yazaar/StreamElements-Local-Cloudbot/wiki/Send-chat-messages).
<br><br>
## List users in channel
### Python
```C#
requests.get('https://tmi.twitch.tv/group/user/' + init_data['twitch_channel'] + '/chatters')
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/users/channels', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/users/channels', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
## Add or remove points from 1 user
### Python
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
EventData['StreamElementsAPI'].append({'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/-100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
## Add or remove points from multiple users
### Python
`mode` is `add` in this example, but you might as well want to use set, which is what it sounds like, set the points to the specified value.
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel', 'options':{'type':'put', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}, 'json':{'mode':'add', 'users':[{'username':'username1', 'current':500},{'username':'username2', 'current':500}]}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel', 'options':{'type':'put', 'headers':{'Content-Type':'application/json'}, 'include_jwt':true, 'json':{'mode':'add', 'users':[{'username':'yazaar','current':399},{'username':'yazaar1337','current':399}]}}})
```