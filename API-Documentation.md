# (server)^2 Modification API  
  
This page serves as a reference to every part of the (server)^2 Modification API.  
  
  
## Functions
* SSCore.say(_string_ **text**, _int_ **to-CN**, _int_ **exclude-CN**)  
> Prints text to the server chat. `to-CN` and `exclude-CN` will default to -1.  
  
* SSCore.log(_string_ **message**, _int_ **level**, _string_ **sender**)  
> Writes to the server log. Valid levels:  
> * 0 _(Debug)_  
> * 1 _(Verbose)_  
> * 2 _(Info)_  
> * 3 _(Warn)_  
> * 4 _(Error)_  
> * 20 _(Fatal)_  
> * 21 _(Shutdown)_  
> * 22 _(Chat)_  
> The sender is what Module is sending the log message.  
  
* fileExists(_string_ **filename**)  
> Returns true or false.  
  
* SSCore.runModule(_string_ **modulename**, _boolean_ **unload**, _boolean_ **return_boolean**)  
> Runs a (server)^2 Module. `unload` determines whether or not to run the Module in unload mode.  
> `return_boolean` determines whether or not the function will return true if it succeeds.  

* SSCore.printChat(_string_ **text**, _int_ **CN**, _string_ **chat_prefix**, _boolean_ **is_team**, _boolean_ **is_me**)  
> Prints pre-processed chat to the server chat.  
  
## Settable
* _boolean_ **SSCore.enableLog** `= true`  
* _boolean_ **SSCore.debugMode** `= false`  
* _boolean_ **SSCore.logInfo** `= true`  
* _boolean_ **SSCore.chatEcho** `= true`  
* _boolean_ **SSCore.colouredChat** `= true`  
* _boolean_ **SSCore.useAdminSystem** `= false`  
* _boolean_ **SSCore.useChatFilter** `= false`  
* _string_ **SSCore.serverColours.primary** `= "\f4"`  
* _string_ **SSCore.serverColours.secondary** `= "\f3"`  
* _string_ **SSCore.serverColours.chatPublic** `= "\f0"`  
* _string_ **SSCore.serverColours.chatTeam** `= "\f1"`  
  
## Constants
* SSCore.baseversionCore = `"verion of the Core"`  
* SSCore.baseversionAPI = `"version of the Core API"`  
* SSCore.versionCore = `"full version of the Core"`  
* SSCore.versionAPI = `"full version of the Core API"`  
* unix = `true` or `false` (Depends on system)  
* blank = ""  
* space = " "  
  
## Handlers  
**To extend a handler, use the following code in your Module:**  
  
    handlername.yourextensionname = {  
    function (your, arguments, go, here)
        yourfunctionhere()
    end
    }
  
For example, your Module could include the following code:  
  
    handlerPlayerConnect.connectmessage = {
        function (CN)
            SSCore.say(getname(CN) .. " connected! Welcome!")
        end
    }
  
Note that the function should be anonymous.  
  
**IT IS HIGHLY RECOMMENDED THAT YOU INCLUDE THE FOLLOWING CODE IN YOUR onModuleUnload() IF YOU EXTEND A HANDLER**  
`handlername.yourextensionname = nil`  
Or, in the case of the example above:  
`handlerPlayerConnect.connectmessage = nil`  
  
  
### List of extendible Handlers:  
handlerPlayerSpawn `= {}`  
handlerPlayerConnect `= {}`  
handlerPlayerDisconnect `= {}`  
handlerPlayerDamage `= {}`  
handlerPlayerDeath `= {}`  
handlerArenaWin `= {}`  
handlerMapChange `= {}`  
handlerMapEnd `= {}`  
handlerPlayerTeamChange `= {}`  
handlerPlayerItemPickup `= {}`  
handlerExtension `= {}`  
handlerPlayerCallVote `= {}`  
handlerPlayerShoot `= {}`  
handlerFlagAction `= {}`  
handlerLuaNotice `= {}`  
handlerBlRead `= {}`  
handlerPasswordsRead `= {}`  
handlerMaprotRead `= {}`  
handlerPlayerRoleChange `= {}`  
handlerPlayerRoleChangeTry `= {}`  
handlerPlayerNameChange `= {}`  
handlerPlayerWeaponChange `= {}`  
handlerItemRespawn `= {}`  
handlerItemSpawn `= {}`  
handlerPlayerSayText `= {}`  
handlerPlayerSayVoice `= {}`  
handlerPlayerWeaponReload `= {}`  
handlerVoteEnd `= {}`  
handlerPlayerSpawnClientSide `= {}`  
handlerPlayerSwitchSpectCn `= {}`  
handlerPlayerSuicide `= {}`  
handlerPlayerVote `= {}`  
handlerPlayerSendMap `= {}`  
handlerPlayerDeathAfter `= {}`  
handlerPlayerSpawnAfter `= {}`  
handlerPlayerDamageAfter `= {}`  
handlerPlayerTeamChangeAfter `= {}`  
handlerPlayerItemPickupAfter `= {}`  
handlerPlayerSayTextAfter `= {}`  
handlerPlayerRoleChangeAfter `= {}`  
handlerItemRespawnAfter `= {}`  
handlerItemSpawnAfter `= {}`  
handlerPlayerSayVoiceAfter `= {}`  
handlerVoteEndAfter `= {}`  
handlerPlayerSendMapAfter `= {}`  
handlerWhois `= {}`  
handlerWhoisAfter `= {}`  
handlerPlayerDisconnectAfter `= {}`  
handlerPlayerShootAfter `= {}`  
handlerMasterServerUpdate `= {}`  
handlerMasterServerCommand `= {}`  
handlerMasterServerCommandAfter `= {}`  
handlerPlayerBanThresholdReach `= {}`  
handlerPlayerKickThresholdReach `= {}`  
handlerConfigReread `= {}`  
handlerConfigRereadAfter `= {}`  
handlerPlayerRemoveMapAfter `= {}`  
handlerPlayerPreconnect `= {}`  
handlerPlayerSwitchEditing `= {}`  
handlerPlayerRemoveMap `= {}`  