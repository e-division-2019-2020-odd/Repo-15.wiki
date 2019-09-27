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
||Safety|-6|
|2|Time usage|Datum|
||Weight|Datum|
||Affordable|Datum|
||Safety|Datum|
|3|Time usage|+9|
||Weight|+8|
||Affordable|+7|
||Safety|+6|
|4|Time usage|
||Weight|
||Affordable|
||Safety|

# 4.SELECTED DESIGN
according to the PUGH chart ,design 3 scores the highest and is the best among the 4 designs,design 1 is selected

![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/WhatsApp%20Image%202019-09-27%20at%2013.20.45(1).jpeg)








# 5.CLUSTERING OF SUB FUNCTIONS AND FUNCTIONS TO SUB SYSTEM IN FUNCTION TREE


![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/wob.jpeg)






# 6.IDENTIFIED LIST OF SUBSYSTEM

|functions|sub functions|
|---------|-------------|
|remote control|selection of type of locomotion|
|sensing mechanism|sense and check obstacles|
|data monitoring|it can display battery remaining|
|on/off the bot|supply power to all electronic components|














# 7.FUNCTIONAL TREE VS COMPONENT HIERARCHY

FUNCTIONAL STRUCTURE

![](https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/ft.jpeg)


CLUSTERING OF ASSOCIATED FUNCTIONS AND SUB FUNCTIONS INTO MODULE

https://github.com/e-division-2019-2020-odd/Repo-15/blob/master/wob.jpeg

COMPONENT HIRERACHY









# 8.SYSTEM INTERACTION DETAILS



|--|--|locomotory unit|sensing unit|basement unit|
|--|--|---------------|------------|-------------|
|working unit|material|no|yes|no|
||energy|yes|yes|no|
||data|no|no|yes|
||spatial|yes|no|no|

1.there is no transfer of material from launching to locomotory but there is transfer of energy 

2.there is transfer of material from working unit to controlling unit

3.there is no transfer of material from working to instruction unit




|--|--|working unit|sensing unit|basement unit|
|--|--|------------|------------|-------------|
|locomotory unit|material|no|no|no|
||energy|yes|yes|no|
||data|no|no|yes|
||spatial|yes|no|no|

1.as there is battery in the basement there is no flow of energy from the basement to working unit and sensing unit

2.launching unit should be moved in order to set the target so there is motion between the working and basement

3.the movement is controlled by remote control



|--|--|working unit|locomotory unit|basement unit|
|--|--|------------|------------|-------------|
|sensing unit|material|yes|no|no|
||energy|no|yes|no|
||data|no|no|yes|
||spatial|yes|no|no|

1.there is no transfer of material from sensing to working unit

2.controlling of sensing is done by ir sensors


|--|--|working unit|locomotory unit|sensing unit|
|--|--|------------|------------|-------------|
|basement unit|material|no|no|no|
||energy|no|no|no|
||data|no|no|no|
||spatial|yes|yes|yes|

1.working is controlled by remote
