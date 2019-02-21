# Glass box representation: 
## Identified subsystem list: 
|Sl.No|sub system name|
|-----|---------------|
|01.|controlling unit|
|02.|movement unit|
|03.|Attacking unit|
|04.|Defencing unit|

***
## INTERACTION DETAILS: 

|controlling unit|movement unit|attacking unit|defencing unit|
|-|------------|------------|------------| 
|Energy interaction|1|1|1|
|Data interaction|1|0|0|
|Material interaction|0|0|0|
|Spatial interaction|1|1|1|

EXPLANATION:

There is a energy interaction between gesture detection unit ,movement unit , attack unit and defence unit. data interaction happens between gesture detection unit and movement unit. There is no material interaction interaction between all the subsystems and all of them have spatial interaction with each other since one is connected with another by the means of motors, actuators etc.

***

|movement unit|gesture controlling unit|attacking unit|defencing unit|
|-|------------|------------|------------| 
|Energy interaction|1|1|1|
|Data interaction|0|1|0|
|Material interaction|0|0|0|
|Spatial interaction|1|1|1|

EXPLANATION:
             
Energy interaction happens between gesture controlled unit in the form of power or battery, attacking unit and defencing unit. Data interaction happens between movement and gesture controlled unit in the signals and no interaction exist between attacking ,defencing and gesture detection unit.and also no material interaction between gesture,movement, defencing and attacking unit. here movement unit has the spatial interaction with gesture unit,attacking unit and defencing unit.

***

|attaking unit|gesture controlling unit|movement unit|defencing unit|
|-|------------|------------|------------| 
|Energy interaction|1|1|1|
|Data interaction|0|1|0|
|Material interaction|0|0|0|
|Spatial interaction|1|1|1|

EXPLANATION:
              
Energy interaction happens between gesture detection ,movement unit and defence unit with attacking unit.
Attacking unit has data interaction with gesture detection and defencing unit. Attacking unit has no data interaction with gesture detection and defencing unit. Attacking unit has no material interaction with all other subsytems . spatial interaction happens between gestrure detection ,movement unit,attacking unit and defencing unit. 
***
|defencing unit|gesture detection unit|movement unit|attacking unit|
|-|------------|------------|------------| 
|Energy interaction|1|1|1|
|Data interaction|0|1|0|
|Material interaction|0|0|0|
|Spatial interaction|1|1|1|

EXPLANATION:
          
Energy interaction is present between all the subsystems i.e defencing unit ,gesture detection unit,movement unit, attacking unit . data interaction happens between movement unit and defencing unit and no interaction exist between gesture detection unit and attacking unit.No material interaction exist between all the subsystems. spatial interaction exists between all the subsystems i.e defencing unit ,gesture detection unit ,movement unit and attacking unit. 

