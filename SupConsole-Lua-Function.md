# Sup Console Lua Function 
## ARGUMENT FUNCTION

### IS AN ARGUMENT
**isArg(argument)**
  **return : isAnArgument (boom)**
sample : 
 when there is an argument ls (appname ls)
```lua     
 isArg("ls") 
```
true

 when there is not argument ls (appname)
```lua     
 isArg("ls") 
```
false

### GET COMMAND ARGUMENT 
**note**  : a command argument is an argument called between '{' and '}'
   example : appname {hello world} ; the command argument is "hello world" 

**getCommarg()**
**  return : command argument**



## UTILITY FUNCTION

### LOG
**log( logstring, logtype)**
**  return : nothing **
log the 'logstring' in the terminal, logtype is a string it can be 
 - "error" : it will put [ERROR] (in red) before the 'logstring'
 - "warning" : it will put [WARNING] (in yellow) before the 'logstring'
 - "normal" : it will put [INFO] (in green) before the 'logstring'
 - "null" : it will put nothing before the 'logstring'
sample : 
```lua     
log("hello world", "info")
``` 
will print "[INFO] hello world" in the terminal

### GET VER
**getVer()**
  **return : majorVersion, minorVersion, subVersion**

### GET FILE PATH 
**getFilePath()**
**  return : current file path**

### GET FILE PATH INVERT SLASH
**getFilePathIS()**
**  return : current file path**
getFilePathIS() return the file path but / become \

### GET FILE PATH NORMAL SLASH
**getFilePathNS()**
**  return : current file path**
getFilePathNS() return the file path but \ become /

### SET FILE PATH 

**getFilePathNS(path)**
**  return : nothing**
set the file path