# Below are the identified and prioritised objectives.

1. Time of usage.
2. Weight.
3. Affordable.
4. Safety.

# 1. Assigning weightage for the stated objectives.

 |Objectives|Weightage|
 |----------|---------|
 |Time of usage|9|
 |Weight|8|
 |Affordable|7|
 |Safety|6|

 # 2.PUGH CHART

|Objectives|Design 1|Design 2|Design 3|Design 4|
|----------|--------|--------|--------|--------|
|TIME USAGE|++|datum|+|-|
|WEIGHT|-|datum|+|+|
|AFFORDABLE|0|datum|+|--|
|SAFETY|-|datum|+|0|
|+ SCORE|+18|datum|+30|+8|
|- SCORE|-14|datum|0|-23|
|TOTAL SCORE|+4|datum|+30|-15|


# 3.JUSTIFICATIONS:

|DESIGN IDEA NO|OBJECTIVES|SCORE GIVEN|JUSTIFICATION|
|--------------|----------|-----------|-------------|
|1|Time usage|+18|because it has lithium-ion battery.|
||Weight|-8|Structure is made up of metal.|
||Affordable|0|
||Safety|-6|The body is not made up of rugged armour covering.
|2|Time usage|Datum|datum|
||Weight|Datum|datum|
||Affordable|Datum|datum|
||Safety|Datum|datum|
|3|Time usage|+9|Its works through li-ion battery.|
||Weight|+9|The whole structure is made in such a way that it has formations in it which makes the structure light weighted.|
||Affordable|+7|
||Safety|+6|The body has rugged armor coverings which is safety for the purpose of demonstration in labs.|  
|4|Time usage|-9|
||Weight|+8|because it has only two servo motor.|
||Affordable|-14|
||Safety|0|

# 4.SELECTED DESIGN
ACCORDING TO THE PUGH CHART ,DESIGN 3 SCORES THE HIGHEST AND IS BEST AMONG 4 DESIGNS,DESIGN 3 IS SELECTED
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/WhatsApp%20Image%202019-09-27%20at%2013.20.45(1).jpeg)


![legs](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/hs.jpeg)





# 5.CLUSTERING OF SUB FUNCTIONS AND FUNCTIONS TO SUB SYSTEM IN FUNCTION TREE

![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/1)
# 6.IDENTIFIED LIST OF SUBSYSTEM

|Functions|Sub functions|
|---------|-------------|
|Remote control|selection of type of locomotion|
|Sensing mechanism|sense and check obstacles|
|Data monitoring|it can display battery remaining|
|on/off the bot|supply power to all electronic components|














# 7.FUNCTIONAL TREE VS COMPONENT HIRARCY
FUNCTIONAL TREE
![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/2)


COMPONENT HIERARCHY

![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/CMH)








# 8.SYSTEM INTERACTION DETAILS



|--|--|locomotory unit|sensing unit|basement unit|
|--|--|---------------|------------|-------------|
|Working unit|material|no|yes|no|
||Energy|yes|yes|no|
||Data|no|no|yes|
||Spatial|yes|no|no|

1.There is no transfer of material from launching to locomotory but there is transfer of energy 
2.There is transfer of material from working unit to controlling unit
3.There is no transfer of material from working to instruction unit




|--|--|Working unit|Sensing unit|Basement unit|
|--|--|------------|------------|-------------|
|Locomotory unit|Material|no|no|no|
||Energy|yes|yes|no|
||Data|no|no|yes|
||Spatial|yes|no|no|

1.As there is battery in the basement there is no flow of energy from the basement to working unit and sensing unit
2.Launching unit should be moved in order to set the target so there is motion between the working and basement
3.The movement is controlled by remote control



|--|--|Working unit|locomotory|basement unit|
|--|--|------------|------------|-------------|
|Sensing unit|material|yes|no|no|
||Energy|no|yes|no|
||Data|no|no|yes|
||Spatial|yes|no|no|

1.There is no transfer of material from sensing to working unit
2.Controlling of sensing is done by IR sensors


|--|--|Working unit|locomotory|sensing unit|
|--|--|------------|------------|-------------|
|Basement|material|no|no|no|
||Energy|no|no|no|
||Data|no|no|no|
||Spatial|yes|yes|yes|

1.Working and sensing is controlled by remote