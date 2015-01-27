# (server)^2 Modification API  
  
This page serves as a reference to every part of the (server)^2 Modification API.  
  
  
## Functions
* SSCore.say(_string_ **text**, _int_ **to-CN**, _int_ **exclude-CN**)  
> Prints text to the server chat. to-CN and exclude-CN will default to -1.  

* SSCore.log(_string_ **message**, _int_ **level**, _string_ **sender**)  
> Writes to the server log. Valid levels:  
> * * 0 _(Debug)_  
> * * 1 _(Verbose)_  
> * * 2 _(Info)_  
> * * 3 _(Warn)_  
> * * 4 _(Error)_  
> * * 20 _(Fatal)_  
> * * 21 _(Shutdown)_  
> * * 22 _(Chat)_  
> The sender is what Module is sending the log message.  
  
## Booleans
<>  
  