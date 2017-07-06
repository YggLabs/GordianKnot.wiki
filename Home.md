# GordianKnot Basics
## Setting Permissions
"/luckperms group Engineer1 permission set DungeonEdit true career=Engineer"  
"/luckperms group Explorer1 permission set teleportToDungeon true career=Explorer"  
## Changing a users career
"/lp user worm meta set career Engineer"
## An example of setting prefixes based on what career a user has
"/lp group engineer1 meta set prefixEng [A]Eng1 career=Engineer"  
"/lp group engineer1 meta set prefixEng [D]Eng1 career=Explorer"  
"/lp group explorer1 meta set prefixExp [A]Exp1 career=Explorer"   
"/lp group explorer1 meta set prefixExp [D]Exp1 career=Engineer"   

Where [A] indicates an 'active' Color, and [D] an 'inactive' color.

With chat format

<{prefixEng} {prefixExp} {name}> {message}

Should result in 
```
<[A]Eng1 [D]Exp1 ryantheleach> message career=engineer
<[D]Eng1 [A]Exp1 ryantheleach> message career=explorer
```