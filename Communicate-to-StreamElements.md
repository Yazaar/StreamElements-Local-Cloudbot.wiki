Both Python and HTML/JavaScript have the possibility to communicate to StreamElements, but in 2 different ways.
<br><br>
## Python
To communicate with Python, create a HTTP request to the main program. I would recommend to use the `requests` module which is preinstalled on the `.exe` version. Open up the StreamElements documentation ([found here](https://docs.streamelements.com/reference) and [here](https://developers.streamelements.com/)) and find the endpoint that you wish to call.
<br><br>
Here is a template about how the request works, the Initialize function gives you the port onload which is all that you need to know about the current user. You might have to include the channel-id inside of the request, replace this with `:channel` and the main program will replace it with correct id. The endpoint is NOT the whole endpoint but everything after `https://api.streamelements.com/`. Create a post request with the URL and include json. The json object have include 2 keys, endpoint and options. `Endpoint` is the API endpoint and options is another dictionary. Options contains the key `type` which has the value `post`, `get`, `put` or `delete` depending on the endpoint. Options may as well include the key `include_jwt` which has the value `True` or `False`. Other headers that have to be included for the endpoint are added to the key `headers`. Follow the example down below.
```C#
requests.post('http://localhost:' + str(port) + '/StreamElementsAPI', json={'endpoint':'kappa/v2/points/:channel/yazaar/200', 'options':{'type':'put', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
The request above returns data to you but it is slow. A solution to this is to use **method 2** which is to use `EventData` and this variable is passed thru the `Initialize` function (second argument). The downside with this method is that the request is queued and not executed on demand, your script keeps on going without waiting for it to happend. But method 1 waits until the API execution is finished and gives you the response back. The structure of `EventData['StreamElementsAPI']` (and the others) should be identical to a traditional HTTP request.<br>
Example:
```C#
EventData['StreamElementsAPI'].append({'endpoint':'kappa/v2/points/:channel/yazaar/200', 'options':{'type':'put', 'include_jwt':True, 'headers':{'Content-Type':'application/json'}}})
```
## HTML/JavaScript
Each HTML/JavaScript project should be connected to the main programs socket to unlock the possibility to communicate to the StreamElements API. Look thru the HTML/JavaScript structure for a good sense about how this can be done.
<br><br>
Lets assume that the socket has the name `sio` (for socket-io).<br>
Use the socket event `StreamElementsAPI` and give it the data formed as a dictionary. This dictionary has the same structure as the http post request. (Look up at Python if confused)
```JavaScript
sio.emit('StreamElementsAPI', {'endpoint':'kappa/v2/points/:channel/yazaar/200', 'options':{'type':'put', 'include_jtw':true, 'headers':{'Content-Type':'application/json'}}})
```