 ------------------------------------------------------
 
	Mar 22, 2017
 ----------------------------------
###   TASKS

 1. Add a new function *"findobj2"* in *"object.c"* which searches for an object in a list of objects so that it can find objects when they're inside containers
 
 2. The *"take"* cmd obtains an object from inside a container whether this container is in the room's or actor's possessions
 
**Description**

Assignment sections 4.2 and 4.3 are committed together to show the implementation of the new *"findobj2"* function. 
 
When adding a new object to a container, the parser's "*sentence/object*" is the container obj and *"sentence/xobject"* is the contained obj. 

The parser is only for first level text and list validation. The *"findobj2"* function will search in the object list after *"findobject"* has found a !NULL contents list
 
**Issues**

 1. Can we cut knife with knife?? potentially yes, not logic but depends on object properties. For now, object.c logic is limited to one object of each type and name per *"room/game"*. Room design is clue.  
 2. After finishing the 2 tasks, the program was crashing when container was in actors possessions and we tried to remove an obj from it. 
 
 >Why wasn't the *"object.c/findobject"* function arguments initially conceptualized as (actor, name) instead of (object, name)? Because *"game.h/object"* struct was not a linked struct before this assignment.
 
 >Once an object is moved to the containers list it will not be  on the the top level actor's or room's list anymore. Carrying a container doesn't mean that the contained object is part of your possessions. 
 
 >Regarding issue N2, a program break point showed an issue when *"object.c/takeobject"* function was searching the *"rclist*" obj. After parser finds an object then the cmd "*takeobject"* enters into play.
 
###   ACTIONS TAKEN

 - Under "*object.c"* created "*findobj2"* and changed "*takeobject"* functions 
 - Learned how to use the VS debugger with break points. It was pretty useful at uncovering issue n2. Added skip "*if(rclist!=NULL)"* to "*object.c/takeobject"* function. 
 - Will complete 4.4 and continue with all attributes exercises in the next assignments just so it makes more sense for the structure of the readme file
 
 
 
 
  
----------------------------------
	Mar 15, 2017
----------------------------------
### TASKS

Add a new function *"findobj2"* in *"object.c"* which searches for an object in a list of objects so that it can find objects when they're inside containers.
 
**Description**
 
The *"findobject"* function is not used by any function in commands.c but only by the parser reading on 2 or 3 arg inputs. Once the input is validated the *"docommand"* function call under *"main.c"* kicks in. 

The examine and take cmds will be using the obj found by the *"object.c/findobj2"* function after successful parsing
 
**Issues**

1. If entering a room lists all objs and if the room has a container obj, entering the room will list all objs every time
2. When we enter a room the function *"listroom"* is used which list all the objects using the contained *"listobjects"* function. This is because *"commands.c"* command calls it
 
 > 
 >I can eliminate this default call from *main* and change the *"look"* command just so only the cmd *"look"* will show the room contents. This might imply changing *"look"* cmd to use *"listobjects/object.c"* function on *"cmd/actor->location->contents"* instead of a generic *"listroom"* function (problem on point 2). 
 >
 >I can make the *"look"* cmd a 2 argument condition, so either *"room"* or *"object"* can be a specified argument then if *obj==container && !locked*, we can call the new *"listobjects"* function
 
###  ACTIONS TAKEN

- Removed entries to auto list objects and desc from *"rooms.c"*
- Moved these entries to *"commands.c"* but changed the *"roomp->contents"* and "*roomp->desc*" pointers to *"commands.c"* pointer syntax *"player->location->contents"* and desc (the latter because the *"docommand"* function under *"commands.c"* only takes actor and sentence as inputs)
- Added legend of commands and shortcuts to the beginning of the game. Should be easy for the user to scroll up if reminding is necessary
- Added l to *"look"* cmd and legend under *"notes/dungeon.dat"*