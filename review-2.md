 PROBLEM DEFINITION:
Design a walking bot it must have high battery life (time of usage) and should be small in size so that we can easily handle,it should be easily maintained, the materials used in bot should not be delicate as it is used by students in lab and the walking bot should move in all 4 directions,the walking bot should be in such a way that the students can understand the walking mechanism,the spider should climb and should detect the obstacles.

                                
# LIST THE INPUTS, OUTPUTS OF THE SYSTEM AND REPRESENT BLACK BOX MODEL:


|Energy/Data/Material|Inputs|Outputs|
|--------------------|-----|-------|
|Energy|Electrical energy|Mechanical energy|
|Material|Remoting the bot with the help of remote sensors.|The bot starts to move OR it starts its mechanism|
|Data|Type of locomotion(climb,rotate,walk)|The result of that locomotion|

#  BLACK BOX MODEL FOR WAKING BOT

![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/Capture4.PNG)

 # LIST THE FUNCTIONS OF THE WALKING BOT:

1. The bot should be controlled through programming.

2. It should sense the obstacles.

3. It should walk and climb.
 
4. The bot should rotate and climb.

5. Some data monitoring can be secured in bot.


# FUNCTION TREE:
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/Capture1.PNG)


# WRITE THE GLASS BOX REPRESENTATION OF THE SYSTEM IN TERMS OF FUNCTIONAL BLOCKS (REQUIREMENTS IN THE WALKING BOT WITH RESPECT TO ACTION)


![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/CAPTURE3.PNG)


# MORPHOLOGICAL CHART

|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|--------|------|------|------|------|
|1.CONTROL|REMOTE CONTROL![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTUKpp5h0P2VLOuI8yPOvxGSttYrowlnv-eCSSPUGG8o4P-U9_1kA)|RADIO CONTROL![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRM9dIFE-dIJTiyAMGGKY9AUuuX1L9uK4DZU9f-_ihLlMiT-nsU)|PROGRAMMING CONTROL![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTmS5lkaqBCZmKC6h4sThdy9UpicitnnTbgvrPLy0mUKt0FXBZ0lA)|INFRARED CONTROL![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSkVbN8XUYiZG16ar_CbjzPUfUiK8e-uvpEyBIkKzdXAxf_2fpABg)|voice control![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQOKoJI-fmSGouBwFMA1snTsPeoyEmFXUSpyg1CscZm78VVFrbk7w)|
|2.SENSING|TEMPERATURE![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQQVSrDMUUhwQAo4cY9hxYR0DSr2jfWtdneYFXrZj4fgcqHkdURag)|ACCELEROMETER![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRLkSOn9Io0l4WvM6rLmM9BWpVj_Mnn3n08SDQBHmLCEUyIMcUO-A)|IR SENSORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTjgpDgmDt2ZS07kcCRTEc6DdbDVx9ChoX6OUvGy0JWShtWeF3fWA)|ARDUNIO SENSORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQdJ1iz6dJPTlCHLtGaZ7nsmGaRgdlq7psyaBzMiH234ACo8eFAXA)|
|3 motors|DC MOTORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRCqn_Dggt17oKOL-GHujT6TB4Ka8eep2vNGmuRy0dRe_YjIyeX4w)|STEEPER MOTORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT0IKCkKviknFZ7fSdy9OhkF0LMWq7DbegA755-ea9U7BDDrWEy)|ARDUNO MOTORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSw1ax33sSVG4sFB4apY4flWnGjjDWgW7cKO7zyqGD7ec6HO-O4Hg)|SERVO MOTORS![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQs6NN_K6So6MOYnCFb8-WyG0D4V5YUIkJrYn5ngEBDyKyDgntk)|
|4.DATA MONITORING|PROCESS MONITORING(INPUTS AND OUTPUTS)![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQf66eguXhmP-tSI_UUKQRm0dOoBzuqBliLbmyNAvnM-YkfUOqn)|COMPLIANE MONITORING(REQUIREMENTS)![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS1m1-hM7ChWQV4jYrU1NCg-n0WWhG4CyvaTC_-Bp-1CMjnpHP6)|CONTEXT MONITORING(OVERALL SETTING)![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRaed8eD4p_SFgQGVlcm8Z7TqXjJFvVAsbxu6EM_Nz9FGcnnXV6ow)|RESULT MONITORING(CHECKING)![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSqn5ZkjXDqOeOScCu8ku3_pRJwYEI9OKvQ0uTixJ7XW9ydmkcB)|




DESIGN 1:
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/pic1.jpeg)



DESIGN 2:
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/pic2.jpeg)
The development of a legged robot which have needed features for search and rescue operations to access to survivors is aimed. Different walking algorithms are designed for this purpose and tested their performance. Six-legged walking robot is affected by environmental conditions thus encountered conditions are minimized. Additionally, the search team which is exposed to the risk of accidents is reduced and more detailed. The investigation about the possibility of problems such as accident, battery life is largely scaled. Control of robot is provided via communications port on computer. The legged robot inspired by spider is developed with the control mechanism and executes various walking behavior. The effectiveness of the robot is measured according to the performance on rough terrain through six legs. Functional algorithms are built for flexible motion against different conditions such as rough terrain, pit. In the same time, the algorithms moving at various speeds related to structure of legs are presented
* This bot consist of a dc motor for each leg
*  operation is by infrared control which controls power ,volume
* I hve used IR sensors for sensing motion,obstrucles 
* process monitoring for tracking reviewing and regulations
* it has remote sensors which has an option of locomtion like jumpping,climbing,rolling 
* it has data of displaying remaining battery

DESIGN 3:
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/pic3.jpeg)
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/pic3.1.jpeg)

DESIGN 4:
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/pic4.jpeg)