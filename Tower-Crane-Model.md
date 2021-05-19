## 模型設置

> tower_crane
> * Transform (Rotatation x = -90)
> 
>> towermast
>> * Mesh Renderer 
>> 
>> Jib
>> * Transform (Control the rotation of jib)
>> 
>>> Camera2
>>> * Camera & Audio
>>> * CameraEntity (Enable when press 2)
>>> 
>>> jib
>>> * Mesh Renderer 
>>> * Transform (Rotatation x = -90)
>>> 
>>>> trolley
>>>> * Mesh Renderer 
>>>> * Rigidbody (not use gravity, is not kinematic, use Addforce to control the movement, set Drag = 1)
>>>>> trolley joint 1
>>>>> * Rigidbody (use gravity, is kinematic) 
>>>>> * Configurable Joint (Control the trolley-to-hook cable length)
>>>>> 
>>>>> trolley joint 2
>>>>> * Rigidbody (use gravity, is kinematic)
>>>>> * Configurable Joint (Control the trolley-to-hook cable length)
>>>>> 
>>>>> trolley joint 3
>>>>> * Rigidbody (use gravity, is kinematic) 
>>>>> * Configurable Joint (Control the trolley-to-hook cable length)
>>>>> 
>>>>> trolley joint 4
>>>>> * Rigidbody (use gravity, is kinematic) 
>>>>> * Configurable Joint (Control the trolley-to-hook cable length)
>>>>> 
>>>>> trolley-to-hook cable
>>>>> * Line Renderer (Let the connection between the trolley and the hook be visible)
>>>>> 
>>>>> hook
>>>>>> joint body
>>>>>> * Rigidbody (not use gravity, is not kinematic) 
>>>>>> * Configurable Joint (generated when attach to an object)
>>>>>> 
>>>>>> cable
>>>>>> * Line Renderer (Let the connection between the hook and the object be visible)
>>>>>> 
>>>>>> assistance line
>>>>>> * Line Renderer (Let the assistance line from the hook downward to the floor be visible)

![crane model](https://github.com/assistantor/icg2020_mid_B/blob/master/picture/crane%20model.png)

## [模型控制](https://github.com/assistantor/icg2020_mid_B/wiki/Tower-Crane-and-Camera-Control#模型控制)

***

> [Back to Top](https://github.com/assistantor/icg2020_mid_B/wiki/Tower-Crane-Model#模型設置)
> > 撰寫人：陳皇佐