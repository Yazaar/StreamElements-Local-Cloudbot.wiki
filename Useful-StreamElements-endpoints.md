# [All API endpoints can be found here](https://developers.streamelements.com/endpoints)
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
## Add or remove points from 1 user
### Python
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/-100', 'options':{'type':'get', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
## Add or remove points from multiple users
NOT YET IMPLEMENTED, BUT COMMING SOON!
### Python
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel', 'options':{'type':'put', 'include_jwt':True, 'json'={'mode':'add', 'users':[{'username':'USERNAME','current':100},{'username':'USERNAME','current':-100}]}}})
```
### HTML/JavaScript
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel/USERNAME_HERE/-100', 'options':{'type':'get', 'include_jwt':True, 'json'={'mode':'add', 'users':[{'username':'USERNAME','current':100},{'username':'USERNAME2','current':-100}]}}})
```