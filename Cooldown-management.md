# Cooldown management
Cooldown management is not something that is built into the software itself, write your own or use the following python class. (I have not coded a cooldown manager for JavaScript, yet at least)
```python
import datetime
class cooldowns():
    def __init__(self):
        self.__userCooldowns = {}
        self.__globalCooldown = datetime.datetime.now()
    
    def onPersonalCooldown(self, user):
        if not user.lower() in self.__userCooldowns:
            return False
        if self.__userCooldowns[user.lower()] < datetime.datetime.now():
            return False
        return True
    
    def onGlobalCooldown(self):
        if self.__globalCooldown < datetime.datetime.now():
            return False
        return True
    
    def setGlobalCooldown(self, seconds):
        if not seconds > 0:
            return {'status':'Error', 'message':'The duration can not be negative or zero...'}
        self.__globalCooldown = datetime.datetime.now() + datetime.timedelta(seconds=seconds)
        return {'status':'Success', 'until': self.__globalCooldown}
    
    def setUserCooldown(self, user, seconds):
        if not seconds > 0:
            return {'status':'Error', 'message':'The duration can not be negative or zero...'}
        self.__userCooldowns[user.lower()] = datetime.datetime.now() + datetime.timedelta(seconds=seconds)
        return {'status':'Success', 'user':user, 'until': self.__globalCooldown}
```
## How to use:
```python
# create the cooldown manager object
cooldownManager = cooldowns()

# Check for personal cooldown
# args:                              user
cooldownManager.onPersonalCooldown('yazaar')
# Returns True if on cooldown
# Returns False if on no cooldown

# Set personal cooldown
# args:                           user  seconds
cooldownManager.setUserCooldown('yazaar', 60)
# Returns {'status':'Success', 'user':'yazaar', 'until':datetime object} if personal cooldown has been set
# Returns {'status':'Error', 'message':'The duration can not be negative or zero...'} if the duration is too small

# Check for global cooldown
# args:                            user
cooldownManager.onGlobalCooldown()
# Returns True if on global cooldown
# Returns False if on no global cooldown

# Set global cooldown
# args:                        seconds
cooldownManager.setGlobalCooldown(5)
# Returns {'status':'Success', 'until':datetime object} if global cooldown has been set
# Returns {'status':'Error', 'message':'The duration can not be negative or zero...'} if the duration is too small
```