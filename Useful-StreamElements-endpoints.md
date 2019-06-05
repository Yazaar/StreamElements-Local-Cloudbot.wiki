# [All API endpoints can be found here](https://docs.streamelements.com/reference)
You are not supposed to run the send message endpoint yourself, please use [the built in](https://github.com/Yazaar/StreamElements-Local-Cloudbot/wiki/Send-chat-messages).
<br><br>
## List users in channel
### Python
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/users/channels', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/users/channels', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
## Add or remove points from user
### Python
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/-100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```