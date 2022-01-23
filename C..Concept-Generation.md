### 2.0 Establish Functions
Step 1: Prepare a list of design functions

                                Table 5: Identified Functions

|SI NO|Functions|
|-----|---------|
|01|Machine should calculate sorted caps|
|02|Machine should sense Bottle caps|
|03|Machine should Alert/beeps after completion of process|
|04|Machine should seperate defective caps|
|05|Machine should have extra storage|
|06|Machine should Notify filled containers|
|07|It should have Manual Indication(On or Off)|

### Problem definition 2.1 :-
Design a Machine which is Semi-Automatic, Portable. It should sort the cap of varing size. It should be user friendly & Hygienic Machine should be recursive & should be adaptable at Room Temt.It should weight Around 5Kg & costs atleast 5000Rs. With dimensions 2ftx2ftx2ft & caps should be sorted per Min & should have 2-3 Hrs Power back up.The Machine should be able to perform various functions like it should calculate the no of caps sorted sense the bottle caps, provide Alert/Beeps after completion of process and should separate defective caps. It should have Extra storage & Notify when the containers are filled & Should have Manual indications(On or Off).

***



### 2.1 Function Tree

![](https://i.ibb.co/SwFds4H/FUNCTION-CHART.png)

Fig 2.1:- Fuction Tree of Bottle Cap Sorting Machine

***



### 2.2 Establishing Means –Morphological Chart

![](https://i.ibb.co/fMnkhsJ/2022-01-19.png)

Fig 2.2:- Morphological Chart Of Bottle Cap Sorting Machine

### 2.3 Conceptual Design

**2.3.1 Concept 1**

![](https://i.ibb.co/f1J5K2Y/IMG-20220123-121619.jpg)

Fig.1 Concept Design 1

***

**2.3.2 Concept Design 2**

![](https://i.ibb.co/7k1gk1J/IMG-20220123-121635.jpg)

Fig.2 Concept Design 2

***

**2.3.3 Concept Design 3**

![](https://i.ibb.co/QmhdGbq/IMG-20220123-121554.jpg)

Fig.3 Concept Design 3

***

**2.3.4 Concept Design 4**

![](https://i.ibb.co/924fDgc/IMG-20220123-121701.jpg)

Fig.4 Concept Design 4

***


# 3.1 Assign Weights to the Objectives

|SI NO|Objectives|Weights|
|-----|----------|-------|
|01|Semi-Automatic|02|
|02|Portable|05|
|03|Cost|06|
|04|Size Of Cap|10|
|05|Recursive|08|
|06|Adaptability|06|
|07|Durability|07|
|08|Hygienic|01|


# 3.2 PUGH Chart

![](https://i.ibb.co/VLjBdXD/2022-01-23-5.png)



# 3.3 Justification For The Given Scores:--->

|SI NO|Design Name|Objective|Score Alloted|Justification For The Given Score|
|-----|-----------|---------|-------------|---------------------------------|
|01|Centrifugal Sorter|Semi-Automatic|Datum|-----------------------------------------------------------------------------------------------------|
|||Portable|Datum|-----------------------------------------------------------------------------------------------------|
|||Cost|Datum|-----------------------------------------------------------------------------------------------------|
|||Size Of Cap|Datum|-----------------------------------------------------------------------------------------------------|
|||Recursive|Datum|-----------------------------------------------------------------------------------------------------|
|||Adaptability|Datum|-----------------------------------------------------------------------------------------------------|
|||Durability|Datum|-----------------------------------------------------------------------------------------------------|
|||Hygienic|Datum|-----------------------------------------------------------------------------------------------------|
|02|Robotic Arm Sorter|Semi-Automatic|2|As compared to Datum the Machine is Partially Automatic|
|||Portable|-10|This Specific Design is bit difficult to handle.So needs to be placed such as to avoid Damages|
|||Cost|-6|This Machine is Bit Expensive|
|||Size Of Cap|10|The Machine can sort variable size of caps|
|||Recursive|-8|This Machine doesn't work recursively|
|||Adaptibility|6|It is Adaptable at Room Temp.|
|||Durability|7|As Compared to the Datum it is more Durable|
|||Hygienic|1|The Model Requires Good and more Maintainance|
|03|Automatic Pushout Sorter|Semi-automatic|2|As compared to Datum the Machine is Partially Automatic|
|||Portable|-5|This Specific Design is bit difficult to handle.So needs to be placed such as to avoid Damages|
|||Cost|6|The Machine is Less Expensive|
|||Size Of Cap|20|As compared to the Datum it can sort more number of caps and different sizes of caps|
|||Recursive|8|It is highly recursive|
|||Adaptibility|0|As compared to Datum it may or may not Adapt|
|||Durability|7|This Machine is Highly Durable|
|||Hygienic|1|The Model Requires Good Maintainance|
|04|Waterfall Cap Sorter|Semi-automatic|-2|The Machine is Totally Automatic|
|||Portable|10|It is easy to handle|
|||Cost|-12|This Machine is Highly Expensive|
|||Size Of Cap|10|The Machine can sort variable size of caps|
|||Recursive|-8|This Machine doesn't work repeatedly|
|||Adaptibility|12|Adaptable at Any Room Temp.|
|||Durability|7|This Machine is Highly Durable|
|||Hygienic|1|The Model Requires Good Maintainance|

***

# Selected Design---->

![](https://camo.githubusercontent.com/5e89549f05f947d832780a5574e753ac61064ac124334b03209093699c11c6ea/68747470733a2f2f692e6962622e636f2f516d68644762712f494d472d32303232303132332d3132313535342e6a7067)

***

# 3.4 Functional Clustering

![](https://i.ibb.co/3W5PW7K/FUNCTION-CLUSTER.png)

# 3.5 Subsystem List

|SI NO|Subsystem|
|-----|---------|
|01|Cap Sorting Unit|
|02|Counting Unit|
|03|Defective Cap Sorting Unit|
|04|Indication Unit|

***


# 3.6 Interaction Details

## 3.6.1CAP SORTING UNIT
|**User Input Selection**|**Pattern Selection**|**Direction & Speed Section**|
|--------------------|-----------------|-------------------------|
|Spatial|NO|NO|
|Data|YES|YES|
|Material|NO|NO| 

## 3.6.2COUNTING UNIT
|**User Input Selection**|**Pattern Selection**|**Direction & Speed Section**|
|--------------------|-----------------|-------------------------|
|Spatial|NO|NO|
|Data|YES|YES|
|Material|NO|NO|

## 3.6.3DEFECTIVE CAP SORTING UNIT
|**User Input Selection**|**Pattern Selection**|**Direction & Speed Section**|
|--------------------|-----------------|-------------------------|
|Spatial|NO|NO|
|Data|YES|YES|
|Material|NO|NO|

## 3.6.4INDICATION UNIT
|**User Input Selection**|**Pattern Selection**|**Direction & Speed Section**|
|--------------------|-----------------|-------------------------|
|Spatial|NO|NO|
|Data|NO|NO|
|Material|YES|YES|





