# (server)^2 Modification API  
  
This page serves as a reference to every part of the (server)^2 Modification API.  
**THIS WIKI IS NOT YET COMPLETED OR UP-TO-DATE. EXPECT A COMPLETE WIKI BY THE FULL v9.0.0 RELEASE OF (server)^2 Modification**  
  
  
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
* _string_ `SSCore.baseversionCore` = **version of the Core**  
* _string_ `SSCore.baseversionAPI` = **version of the Core API**  
* _string_ `SSCore.versionCore` = **full version number of the Core**  
* _string_ `SSCore.versionAPI` = **full version number of the Core API**  
* _boolean_ `unix` = **true** or **false** (Depends on system)  
* _string_ `blank` = **""**  
* _string_ `space` = **" "**  
  
## Adding Commands  
To add commands to the global command table, add the following code to your Module:  
  
    addCommands = {
        ["!newCommandName"] = {
            function (CN, args)
                yourfunctionhere()
            end
        }
    }
  
If you want to add more than one command, simply add a comma after the closing bracket of the last command, and add a blank line before the next command.  
For example, your code could look like this:  
  
    addCommands = {
        ["!stop"] = {
            function (CN, args)
                if not SSCore.requirePerms(4, CN) then return end
                    SSCore.log("Shutting down the server (Sent from player: " .. getname(CN) .. ")...", 21, "The Potato Mod")
                    os.exit()
                end
        },
    
        ["!potato"] = {
            function (CN, args)
                if not SSCore.requirePerms(4, CN) then return end
                    SSCore.say("no potato for you :(", CN)
                end
        }
    }
  
Note that functions should be anonymous, and are **always** called with the arguments (_int_ **CN**, _table_ **args**).  
New commands **MUST** be in the global table newCommands, and will automatically get added or removed, depending on how !loadModule is called (in `load` or `unload` mode).  
  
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