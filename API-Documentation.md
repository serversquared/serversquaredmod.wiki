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
* _boolean_ **SSCore.useMuteSystem** `= false`  
* _boolean_ **SSCore.useChatFilter** `= false`  
* _string_ **SSCore.serverColours.primary** `= "\f4"`  
* _string_ **SSCore.serverColours.secondary** `= "\f3"`  
* _string_ **SSCore.serverColours.chatPublic** `= "\f0"`  
* _string_ **SSCore.serverColours.chatTeam** `= "\f1"`  
  
## Constants
* SSCore.baseversionCore = "**9**"  
* SSCore.baseversionAPI = "**1**"  
* SSCore.versionCore = "**9.0.0**"  
* SSCore.versionAPI = "**1.0**"  
* blank = ""  
* space = " "  