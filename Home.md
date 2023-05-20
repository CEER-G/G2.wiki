# Intruduction of team members.
|Si.no| Name |Roll no | Photo |
|-----|------|--------|-------|
| 01 | Snehal | 703 | |
| 02 | vilas | 711 | |
| 03 | HBilal | 716 | |
| 04 | Saniya | 729 |<img src ="https://github.com/CEER-G/G2/blob/main/pic.jpg" height=200px width=150px/>|

# 1.Problem Definition
## Need Statemant:
An Automatic dispensing machine.
### 1.1 Question and answer
|SI.No|Questions|Answer|Objectives|Functions|Constraints|
|-----|---------|------|---------|---------|-----------|
|1|Is the machine semi automatic or fully automatic?|Semi automatic|yes|
|2|What should be the size of the machine?|1ft*1ft*1ft|||yes|
|3|Machine is fixed or movable?|Movable|yes|
|4|Does the machine run on battery or power supply?|Runs on battery||yes|
|5|What will be weight of the machine?|2kg|||yes|
|6|Can the machine be operated through mobile?|1 card||yes|
|7|Is the machine user friendly?|yes||yes|
|8|Does the machine can be  operated by single person?|yes|yes|
|9|What size cards can be dispensed?|7cm*5cm|||yes|
|10|Does the machine rotate and dispense the cards?|yes||yes|
|11|Does the machine produce lots of noise?|no||yes|
|12|What is the cost of the machine?|Rs 3000|||yes|
|13|Is the machine portable?|yes||yes|
|14|Does the machine use lots of energy?|no||yes|
|15|What other features can be included?|multiple cards can be displayed||yes|
|16|Can the machine be operated through mobile|yes||yes|
|17|How can we switch on the machine?|through mobile|yes|
### 1.2 Basic Survey and requirements
|si.No|observation from surveys|Requirements|
|-----|-----------------------|-----------|
|1|weight of the machine|it should be easy to carry and transport|
|2|No of operations|Machine should rotate accordingly to dispense cards|
|3|Cost|Machine should be built with minimum budget|
|4|No of cards to be dispensed|The machine should dispense one card at atime|
|5|Material to be used|Materials used to built<must be non toxic and light weight|
### Identifying Client's Objectives
Step 1:Prepare a list of design objectives
|si.No|Objectives|
|-----|---------|
|1|Machine should be semi-Automatic|
|2|Machine should be Portable|
|3|Machine shound be user friendly|
|4|Machine should dispense cards|
### problem definition version 1.1 :-
Design a semi-Automatic card dispensing mavchine machine that should rotate accordingly and dispense one card at a time.
### 1.4 Identify contraints 
Step 1:Prepare a list of design constraints
|si.No|Constraints|
|-----|-----------|
|1|Machine should be less weighted|
|2|Dimensions:1ft*1ft*1ft|
|3|Machine should should dispense one card at a time|
|4|cards of size:7cm*5cm can be dispensed|
|5|Machine should work for atleast 1 hour|
|6|Cost of machine should not exceed Rs3000|
### Problem definitions version 1.2:-
design a Semi-Automatic machine which should be less weighted,it should be portable,should be sble to dispense one card at a time,should be user friendly,budged to build the machine should not exceed Rs3000 and it should be able to work for atleast one hour.
## Establish Functions

|SI.no|  Functions  |
|-----|-------------|
|1| Holding the cards|
|2| Rotating the machine |
|3| Card dispensing |
|4| Indicate the process has been completed to the user |

Step 1:Prepare a list of design functions

### 1.5 Function tree
<img src="https://github.com/CEER-G/G2/blob/main/func%20tree.jpg">

# Activity 1
|SI.No|function from user perspective|functions from designer perspective|
|-----|-------------|-----------|
|1|Machine should have card holder|Machine should be semi automatic|
|2|Machine should be automated|Machine should be of 1kg weight|
|3|Machine should be child friendly|speed of machine should be controlled|
|4|Machine should be user friendly|machine should be energy efficient|
|5|machine should be of low cost|machine is designed for playing purpose|
|6|Machine should be of low maintainance|machine is operated by single person|
|7|Machine should be precise while distribution of cards|machine should run on battery|
|8|machine should be portable|machine can be controlled using mobile|
|9|machine should not heat easily|price of the machine will be Rs 3000|

### 2.1 Establishing Means-Morphological Chart

|SI.no| Subfunctions | mean1 | mean2 | mean3 | mean4 |
|-----|--------------|-------|-------|-------|-------------|
|1| Card holding unit| Squarebox | Roundbox | Triangularbox | a pin to hold |
| | |![sq1](https://user-images.githubusercontent.com/131399433/236663740-6cccde71-8e60-4930-bef0-cb34bac177b1.jpg)|![roundbox](https://user-images.githubusercontent.com/131399433/236664208-5f3426bd-649c-4c84-b1d4-83713eeb0b5b.jpg)|![3-106](https://user-images.githubusercontent.com/131399433/236664377-2549389e-5c11-4204-8bbd-6886e3d9eb8b.png)| |
|2|Rotation of the Machine | Dc motor | Stepper motor | Servo motor | Capper |
| | |![51+9dm50prL _SX342_](https://user-images.githubusercontent.com/131399433/236664586-13f02110-3782-4c9b-889d-99a1ec15f1f1.jpg)|![steppermotor](https://user-images.githubusercontent.com/131399433/236664652-5e755d59-c95d-425c-9f37-973e0ec281d3.jpg)|![0009765_1-kw-1000-rpm-brushless-ac-servo-motor_550](https://user-images.githubusercontent.com/131399433/236664834-dac7aa2e-2d17-4121-b03a-f7a0f16add70.jpg)|   |
|3|Distribution of cards | Rotating wheel|Conveyer belt | Dc motor| |
| | |![41G2KK74b0L _SY445_](https://user-images.githubusercontent.com/131399433/236665673-700570f0-744e-4a61-b4fa-edcdc5e0117f.jpg)|![41nRR30nfnL _SX466_](https://user-images.githubusercontent.com/131399433/236665726-e222c325-be20-457c-b3f9-17fd53fdaf24.jpg)|![51+9dm50prL _SX342_](https://user-images.githubusercontent.com/131399433/236830195-8454d916-8a45-44a6-9c98-cc65787a3f02.jpg)
 | |
|4| Indication | Buzzer | LCD Screen | Speaker | LED Indicator |
| | | ![buzzer](https://user-images.githubusercontent.com/131399433/236665938-da9b05a1-9e8f-471b-924b-26f2ea7bf7fa.jpg)|![IMG_4873_edit-1000x1000](https://user-images.githubusercontent.com/131399433/236666039-f2f80f0b-6d9b-48dd-bcff-2e9ea8c4af8b.JPG)|![speaker](https://user-images.githubusercontent.com/131399433/236666144-2f141db9-c33a-4491-b10b-c28defe065a3.jpg)|![61gZtYpzG5S _SY450_](https://user-images.githubusercontent.com/131399433/236666275-fff96dbf-7d28-4e7c-ace0-c972e6ef85c9.jpg)|



## 2.6 Concept Generation
### 2.6.1 Concept 1
<img src ="https://github.com/CEER-G/G2/blob/main/image2.jpg" height=500px width=500px/>|
>
### 2.6.2 Concept 2
<img src ="https://github.com/CEER-G/G2/blob/main/image4.jpg " height=500px width=500px/>|>
### 2.6.3 Concept 3
<img src ="https://github.com/CEER-G/G2/blob/main/image3.jpg" height=500px width=500px/>|>
### 2.6.4 Concept 4
<img src ="https://github.com/CEER-G/G2/blob/main/image1.jpg" height=500px width=500px/>|>
### 2.2 pugh chart
|Design Objectives|Weights|Belt system|Stepper motor|Servo motor|DC motor|
|-----------------|-------|-------------|--------------|-------------|-------|
|asthetic | 9 | Datum | ++ | -- | --|
|installation | 7 | Datum | + | + | -|
|safety | 9 | Datum | ++ | ++ | ++|
|Ease of use | 6 | Datum | + | + |+|
|maintainance | 4 | Datum | ++ | - | --|
|space | 8 | Datum | - | - | +|
|Score(+) |   | 0 | 57 | 31 | 32|
|Score (-) |   | 0 | 8 | 30 | 33|
|Total |   | 0 | 49 | 1 |-1|
  





