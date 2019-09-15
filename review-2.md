# PROBLEM DEFINITION:
Design a walking bot it must have high battery power(time of usage) and should be small in size so that we can easily handle,it should be easily maintained, the materials used in bot should not be delicate as it is used by students in lab and the walking bot should walk in all 4 directions,the walking bot should be in such a way that the students can understand the walking mechanism,the spider should climb and should detect the obstacles.

                                
# LIST THE INPUTS,OUTPUTS OF THE SYSTEM AND REPRESENT BLACK BOX MODEL:


|energy/data/material|inputS|outputs|
|--------------------|-----|-------|
|energy|electrical energy|mechanical energy|
|material|remoting the bot with the help of remote sensors|the bot starts to move OR it starts its mechanism|
|data|type of locomotion(jump,run,walk)|the result of that locomotion|

#  BLACK BOX MODEL FOR WAKING BOT

 |ENERGY(ELECTRICAL ENERGY)|=====|MECHANICAL ENERGY|
 |-------------------------|-----|-----------------|
 |DATA(INSTRUCTING TYPE OF LOCOMOTION TO BE PERFORMED)|=====|THE RESULT OF THAT KIND OF LOCOMOTION|
 |MATERIAL(REMOTING THE BOT)|=====|IT STARTS ITS MECHANISM|             

 # LIST THE FUNCTIONS OF THE WALKING BOT:

1.Operating the bot by remote control.

2.Selection of type of locomotion by pressing in remote sensor.

3.Types of locomotion's like jumping walking climbing.
 
4.Sensing mechanism.

5.Sensing of touch(it moves up by touching its head part).

6.Checking the obstacles.

7.Entertainment.

8.Voices can be inserted in the bot like saying "hello children's".

9.Some data monitoring  can be secured in bot.

10.Data monitoring like it can display time,weather,date.

# FUNCTION TREE:


|1.|REMOTE CONTROL|2.SENSING MECHANISM |3.entertainment|4.DATA MONITORING|5.usage of motors| 
|--|--------------|--------------------|---------------|-----------------|-----------------|    
|* |selection of type of locomotion|* sensing of touch| * voices can be inserted in bot like saying "HELLO CHILDREN'S"|* it can display date time weather|* dc motors|            
|* |types of locomotion like jumping,climbing|* sensing and checking of obstacle|-|-|servo motors|


# WRITE THE GLASS BOX REPRESENTATION OF THE SYSTEM IN TERMS OF FUNCTIONAL BLOCKS (REQUIREMENTS IN THE WALKING BOT WITH RESPECT TO ACTION)


01.selection of type of locomotion=jumping,walking,climbing etc

02.sensing of touch=movies its head upward by touching its head

03.sensing and checking obstacle=if any obstacle change the direction

04.usage of servo and dc motors=fast working of bot with more efficiency

05.display of date time weather=more effective 
 



# MORPHOLOGICAL CHART




|FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|--------|------|------|------|------|
|1.REMOTE CONTROL|VOICE CONTROL|RADIO CONTROL|PROGRAMMING CONTROL|INFRARED CONTROL|
|2.SENSING|TEMPERATURE|ACCELEROMETER|IR SENSORS|LIGHT SENSORS|
|3.MOTORS|DC MOTOR|SERVO MOTORS|STEEPER MOTORS|ARDUNIO MOTOR |
|4.DATA MONITORING|PROCESS MONITORING(INPUTS AND OUTPUTS)|COMPLIANE MONITORING(REQUIREMENTS)|CONTEXT MONITORING(OVERALL SETTING)|RESULT MONITORING(CHECKING)|




