# LSE Python script structure
All Python scripts should contain one or a few of the following functions. They are called whenever a specific event occurs. All functions are optional! An example script should be installed on a fresh install.<br><br>

## Data types
To define the data types of the function's arguments you may import `App.py` within `dependencies.modules`. This file includes:
* Templates: Includes data types for all function arguments
* Errors: Includes errors that may occur during the runtime of the script, while calling LSE methods of Twitch, StreamElements, or Discord
* Tools: Useful objects which can be used to manage the script (such as CooldownManager)

```python
from dependencies.modules.App import Templates
```

## General functions:
* [initialize](#initialize)
* [tick](#tick)
* [toggle](#toggle)
* [newSettings](#newSettings)
* [crossTalk](#crossTalk)
* [webhook](#webhook)

## Twitch functions:
* [twitchMessage](#twitchMessage)

## StreamElements functions:
* [streamElementsEvent](#event)
* [streamElementsTestEvent](#testevent)

## Discord functions:
* [discordMessage](#discordMessage)
* [discordMessageDeleted](#discordMessageDeleted)
* [discordMessageEdited](#discordMessageEdited)
* [discordMessageNewReaction](#discordMessageNewReaction)
* [discordMessageRemovedReaction](#discordMessageRemovedReaction)
* [discordMessageReactionsCleared](#discordMessageReactionsCleared)
* [discordMessageReactionEmojiCleared](#discordMessageReactionEmojiCleared)
* [discordMemberJoined](#discordMemberJoined)
* [discordMemberRemoved](#discordMemberRemoved)
* [discordMemberUpdated](#discordMemberUpdated)
* [discordMemberBanned](#discordMemberBanned)
* [discordMemberUnbanned](#discordMemberUnbanned)
* [discordGuildJoined](#discordGuildJoined)
* [discordGuildRemoved](#discordGuildRemoved)
* [discordVoiceStateUpdate](#discordVoiceStateUpdate)

## initialize
```ruby
async def initialize(data : Templates.Initialize)
```

## tick
```ruby
async def tick(data : Templates.Tick)
```

## toggle
```ruby
async def toggle(data : Templates.Toggle)
```

## newSettings
```ruby
async def newSettings(data : Templates.Settings)
```

## crossTalk
```ruby
async def crossTalk(data : Templates.CrossTalk)
```

## webhook
```ruby
async def webhook(data : Templates.Webhook)
```


## twitchMessage
```ruby
async def twitchMessage(data : Templates.TwitchMessage)
```


## streamElementsEvent
```ruby
async def streamElementsEvent(data : Templates.StreamElementsGenericEvent)
```

## streamElementsTestEvent
```ruby
async def streamElementsTestEvent(data : Templates.StreamElementsGenericEvent)
```


## discordMessage
```ruby
async def discordMessage(data : Templates.DiscordMessage)
```

## discordMessageDeleted
```ruby
async def discordMessageDeleted(data : Templates.DiscordMessageDeleted)
```

## discordMessageEdited
```ruby
async def discordMessageEdited(data : Templates.DiscordMessageEdited)
```

## discordMessageNewReaction
```ruby
async def discordMessageNewReaction(data : Templates.DiscordMessageNewReaction)
```

## discordMessageRemovedReaction
```ruby
async def discordMessageRemovedReaction(data : Templates.DiscordMessageRemovedReaction)
```

## discordMessageReactionsCleared
```ruby
async def discordMessageReactionsCleared(data : Templates.DiscordMessageReactionsCleared)
```

## discordMessageReactionEmojiCleared
```ruby
async def discordMessageReactionEmojiCleared(data : Templates.DiscordMessageReactionEmojiCleared)
```

## discordMemberJoined
```ruby
async def discordMemberJoined(data : Templates.DiscordMemberJoined)
```

## discordMemberRemoved
```ruby
async def discordMemberRemoved(data : Templates.DiscordMemberRemoved)
```

## discordMemberUpdated
```ruby
async def discordMemberUpdated(data : Templates.DiscordMemberUpdated)
```

## discordMemberBanned
```ruby
async def discordMemberBanned(data : Templates.DiscordMemberBanned)
```

## discordMemberUnbanned
```ruby
async def discordMemberUnbanned(data : Templates.DiscordMemberUnbanned)
```

## discordGuildJoined
```ruby
async def discordGuildJoined(data : Templates.DiscordGuildJoined)
```

## discordGuildRemoved
```ruby
async def discordGuildRemoved(data : Templates.DiscordGuildRemoved)
```

## discordVoiceStateUpdate
```ruby
async def discordVoiceStateUpdate(data : Templates.DiscordVoiceStateUpdate)
```
