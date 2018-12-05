## Task 2.1- Problem definition
Newly launched insect museum is willing to make an aesthetically pleasing remote controlled bug bot through which they can show the audience basic features of insect like locomotion, colour, wings ,flexible antennae and their capability of sensing object and light. The bug model should run for 3 hours. It should be user friendly and mostly used by people of all age group. The dimensions of bug should be 15cm*8cm. The approximate weight of bug should be 2.5kg. The model should be rigid with the facility of both recharging batteries and dry cells. The bot should be affordable and should not cross a budget of Rs.4000/-.

## Task 2.2 -Use case diagram

![](https://user-images.githubusercontent.com/42735769/45359307-c44a2100-b5e9-11e8-962f-c189121fb089.png)

## Functional structure
![](https://user-images.githubusercontent.com/42735769/45354824-4f241f00-b5dc-11e8-983f-cd545df76b78.png)

## USER-CASE: SWITCH ON/OFF

|User|System(bug-bot)|
|-----|---------------|
|1]push the 'power on' button on bot|2]Receives the signal of getting switched on|
|                                    |3]Makes a sound as an indication|
|4]Push the 'power off' button on bot|5]Receive the signal of getting switched off|



## USER-CASE: MOVEMENT OF BUG-BOT

|User|System(bug-bot)|
|-----|---------------|
|1]Make a connection with bug bot|2]Gets a connection with the controlling device|
|3]Use the arrow key to move forward|4]Moves forward|
|5]Use the arrow key to move backward|6]Moves backward|
|7]Use the arrow key to move left and then right|8]moves left and then towards right|
|8]Disconnects from the bug-bot|                           |


## USER-CASE: SENSING OF OBSTACLES

|User|System(bug-bot)|
|-----|---------------|
|      |1]Sense the object and makes a beep sound|
|      |2]Starts to flatten its wings|
|3]User change the direction of bug-bot|4]Change its direction|



## USER-CASE: REPLACEMENT OF BATTERIES

|User|System(bug-bot)|
|-----|---------------|
|       |1]Bug bot stops working|
|2]Switch off the controlling device|    |
|3]Removes old discharged dry cells |      |
|4]Put new dry cells |5]Starts working|



## List of inputs and outputs

![](https://user-images.githubusercontent.com/42735769/45355223-77604d80-b5dd-11e8-8fd2-7304b98c814e.png)

## Black box model

![](https://user-images.githubusercontent.com/42718629/45418189-7b55a380-b6a1-11e8-8c22-ee643ec03903.png)

## Glass box

![](https://user-images.githubusercontent.com/42735435/45371116-69272700-b607-11e8-8f3b-4be649b6ed20.png)

## Morphological chart

![](https://user-images.githubusercontent.com/42718629/45355871-39fcbf80-b5df-11e8-8afc-71a7c697cece.png)


### Concept 1

![](https://user-images.githubusercontent.com/42735435/46572861-83f07f80-c9aa-11e8-9cb5-a334638d90b7.jpg)

### Concept 2

![](https://user-images.githubusercontent.com/42735435/46580188-c0b98680-ca3d-11e8-85e8-29929172ac25.jpg)

### Concept 3

![](https://user-images.githubusercontent.com/42735435/46572917-58ba6000-c9ab-11e8-8382-042f47180e45.jpg)

### Concept 4


![](https://user-images.githubusercontent.com/42735435/49531486-61aeab80-f8e0-11e8-8828-fc984c064644.jpg)


Below are identified and prioritised objectives :

1. cost

2. movement of bug bot

3. sensing 

4.shape

5.use of standardized parts

6.ease of use


Assign weightage for the stated objectives  

|OBJECTIVE|	WEIGHTAGE|
|---------|--------|
|Cost|	7|
|Movement of bug bot|	6|
|Sensing |	2|
|Shape 	|8|
|Use of standardized part|	5|
|Ease of use|	9|

 
PUGH Chart

|OBJECTIVE|	Design idea 1|	Design idea 2|	Design idea 3|	Design idea 4|
|--------|-------|-------|-------|------|
|cost|	--|	-|	+|	Datum |
|Movement of bug bot|	++	|--	|--	|Datum|
|Sensing |	+	|-	|--	|Datum |
|Shape |	++	|+	|--	||Datum |
|Use of standardized part|	--|	-|	+|	Datum| 
|Ease of use |	-	|+	|+	|Datum| 
|+score|	30|	17|	21	|     |
|-score|	33|	26|	32|	|
|Total 	|-3|	-9|	-11|0	|

The best concept selected is design idea 1

|Design idea no.| objective | score  given| justification|
|-----------|--------|---------|-------------------|
|               |cost |--|the total cost of the making may cost more than the limit cost as many of the things used are costly|
|             |movement of bug bot|++|here there is use of wheels by which the movement is easy and faster|
|    1    | sensing |+|the sensors are provided at the top of the bug bot and hence the sensing is at faster rate|
|          |shape|++|the shape of this model is oval and hence it has good appearance |
|          |use of standardized part|--|the making   of this model requires lots of complicated circuit |
|         |ease of use|-|the making of this model requires many working parts hence so it should be handled by adults|

|Design idea no.| objective | score  given| justification|
|-----------|--------|---------|-------------------|
|               |cost |-|compared to previous one there no use of high cost circuits |
|             |movement of bug bot|--|here there is use of rods which may not be stable all the times|
|    2    | sensing |-|the sensors are fixed to the upper end of the bot hence the sensing will not be efficient |
|          |shape|+|basically the model is aesthetically beautiful as all the circuit are struck inside the model |
|          |use of standardized part|-|the making   of this model does not requires lots of complicated circuit |
|         |ease of use|+|the making of this model is simple without much use of complicated system |


## PRODUCT ARCHITECHTURE

### GLASS BOX CLUSTERING

![](https://user-images.githubusercontent.com/42735435/46580261-09257400-ca3f-11e8-9d81-82296380d815.png)


![](https://user-images.githubusercontent.com/42735435/47713310-02fe6e00-dc60-11e8-98fd-a16a15252e4c.png)


![](https://user-images.githubusercontent.com/42735435/47713745-07775680-dc61-11e8-8793-667ba2b9ad82.png)

## INTERACTION DETAILS

![](https://user-images.githubusercontent.com/42735435/47715893-211b9c80-dc67-11e8-8e3d-89bd423ee86b.png)


![](https://user-images.githubusercontent.com/42735435/47715991-5e802a00-dc67-11e8-9939-0a3434084c92.png)

# IMPLEMENTATION

## SPRINT 1





![](https://user-images.githubusercontent.com/42735769/49509839-86892b80-f8ac-11e8-8648-cca55912fd09.png)



bill of materials

|SL.NO.|	Part name|	Materials with which the parts is to be made of	|Description about parts|Quantity| 
|------|-------|-------|-----|-------|
|1.|	base|	Acrylic sheet|	Length :200mm Width :120mm|1|
|2.|	wheels|	--|	10mm diameter|	2	|--|
|3.|	4 channel relay	|--	|--|	1|	--|
|4.|	Motor holder 	|T shaped| acrylic sheet 5mm|	1|
|5.|	Bo motor	|--	|--|	2|	--|
|6.|	Nuts and bolts|	--	|M2 x 25mm	|8|





SPRINT 2
![image](https://user-images.githubusercontent.com/42735769/49510202-82114280-f8ad-11e8-81f2-b9d412662301.png)






|sl.no.|Part Name| Material with which the part is made up of | Description about parts | Quantity required|
|------|------|-------|---------|--------|
|1.| DC motor|--|--|1|
|2.|Gear |--|--|2|
|3.|flying mechanism stand|Acrylic sheet|Thickness:3mm|1|
|4.|flying mechanism parts|Acrylic sheet|Thickness:3mm|8|
|5.|flying mechanism gears|Acrylic sheet|thickness:3mm|2|
|6.|single channel relay|--|--|1|
|7.|nuts and bolts|--|M1x10mm|20|

SPRINT 3

![image](https://user-images.githubusercontent.com/42735769/49508785-97846d80-f8a9-11e8-832c-2c18cc7534af.png)

|sl.no.|Part name|Material with which the part is made up of|Description about part|Quantity required|
|-------|-------|--------|--------|-----|
|1.|cover |Acrylic sheet|length:200mm breadth :120mm|1|
|2.|bot eyes|ultrasonic sensor|--|HC-SR04|1|
|3.|connectivity|bluetooth module|HC-05|1|
|4.|charge|battery|6v|1|
|5.|light|led|2v|2|



Statement of expenditure

|sl.no.|item with description|Quantity|Price in Rs.|
|------|-------|-------|--------|
|1.|Ardiuno uno| 1|420|
|2.|bluetooth module|1|240|
|3.|ultrasonic sensor|1|100|
|4.|bo motor|2|160|
|5.|DC motor|1|230|
|6.|6v lead acid battery|1|250|
|7.|single channel relay|5|450|
|8.|jumper wires|30|60|
|9.|led lights|2|10|
|10.|9v battery|1|50|
|11.|cable|1|70|
|12.|decoration|--|250|
|             total      |2600|





