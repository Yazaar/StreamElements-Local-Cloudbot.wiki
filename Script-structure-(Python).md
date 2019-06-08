All Python scripts should contain one or a few of the following functions. They are called whenever a specific event occurs. All functions are optional! An example script should be installed on a fresh install.<br><br>

Jump to specific function:
* [Initialize](#initialize)
* [Execute](#execute)
* [Tick](#tick)
* [Event](#event)
* [TestEvent](#testevent)
* [Toggle](#toggle)
* [CrossTalk](#crosstalk)
* [NewSettings](#newsettings)

## Initialize
```C#
Initialize(data, EventData)
```
This function runs each time that you load the script, data includes a dictionary which includes the keys `port` and `twitch_channel`. `port` is the server port, `twitch_channel` is the twitch channel that the TMI is listening on.
<br><br>
`data:`
```
{
    "port":8080,
    "twitch_channel":"SomeChannel"
}
```
`EventData` includes a dictionary with 4 keys, each one of them can be used to execute commands fast and easy but the catch is that nothing is returned if you pass something with an error (the request is deleted silently without errors). You are not allowed to change, delete or add keys **(this dictionary is shared between all scripts... Do not ruin it)** but you are supposed to use the `.append` keyword on each key.<br>
```
{
    'SendMessage':[],
    'StreamElementsAPI':[],
    'ScriptTalk':[],
    'CrossTalk':[]
}
```
Examples:
```C#
EventData['SendMessage'].append({'bot':'local', 'message':'Hello from EventData!'})
EventData['StreamElementsAPI'].append({... ...})
EventData['ScriptTalk'].append({... ...})
EventData['CrossTalk'].append({... ...})
```
Each list should follow the same standard as a normal HTTP request.
<br><br>
`EventData:`
<br><br>
## Execute
```C#
Execute(data)
```
This function occurs for each chat message.
<br><br>
This is what `data` contains:
```
{
    "raw": "@badge-info=;badges=broadcaster/1,bits-charity/1;color=#9ACD32;display-name=Yazaar;emotes=64138:18-26;flags=;id=528edb99-9b26-4559-be38-5cdfdadfe931;mod=0;room-id=64242999;subscriber=0;tmi-sent-ts=1558820533444;turbo=0;user-id=64242999;user-type= :yazaar!yazaar@yazaar.tmi.twitch.tv PRIVMSG #yazaar :test message here SeemsGood",
    "badges": {
        "broadcaster": "1",
        "bits-charity": "1"
    },
    "message": "test message here SeemsGood",
    "moderator": true,
    "subscriber": false,
    "turbo": true,
    "name": "Yazaar",
    "room": "64242999",
    "id": "528edb99-9b26-4559-be38-5cdfdadfe931",
    "utc-timestamp": "2019-05-25 21:42:13",
    "emotes": {
        "64138": ["18-26"]
    }
}
```
<br><br>
## Tick
```C#
Tick()
```
This function occurs each time that there are no other functions to handle. Nothing fancy, just a function that runs regularly.
<br><br>
## Event
```C#
Event(data)
```
This function occurs each time that an StreamElements or twitch event takes place.
<br><br>
This is what `data` contains (found [here](https://developers.streamelements.com/endpoints/activities#activity-type)):
```
{
    channel: Number;
    type: String;
    provider: String;
    providerId: String;
    createdAt: Date;
    flagged: Boolean;
    data: {
        username: String;
        tier: String;
        currency: String;
        amount: Number
        message: String;
        avatar: String;
        sender: String;
        gifted: Boolean;
    }
}
```
<br><br>
## TestEvent
```C#
TestEvent(data)
```
This function occurs each time that you generate a test event from StreamElements.
<br><br>
## Toggle
```C#
Toggle(state)
```
This function occurs whenever the user toggles the script on the website.
<br><br>
state is True (enabled) or False (disabled)
<br><br>
## CrossTalk
```C#
CrossTalk(data)
```
This function occurs whenever you send data between scripts as well as whenever you send data from HTML/JavaScript to python script!<br>
What `data` contains depends on the user who sends the data.
<br><br>
## NewSettings
```C#
NewSettings(data)
```
This function occurs whenever new settings are saved, but the script have to be specified inside of the `SettingsUI.json` file!<br>
`data` contains fresh settings in form of a dictionary
```
{
    "Variable1":"Hello Friend",
    "Variable2":25
}
```