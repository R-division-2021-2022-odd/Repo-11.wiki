1.) MOTOR SIZING :-
We will be using only one DC motor for Tomato Sorting.

REQUIRED FORMULAE :-
T = M x A x D /2
where;

T= Torque

M= Mass

A= Acceleration

D= Diameter

REQUIRED INFORMATION :-
|RATED RPM AT 12 V|	RATED TORQUE IN Kg - Cm AT 12 V|
|-----------------|------------------------------------|
|1000|0.12|
|500|0.25|
|300|0.35|
|200|0.5|
|150|0.8|
|100|1.2|
|60|2|
|30|4|
|15|8|
|10|12|
|3.5|30|
MATERIAL 1	MATERIAL 2	COEFFECIENT OF FRICTION
Aluminum	Aluminum	1.05
Aluminum	Steel	0.45
Glass	Glass	0.9
Glass	Metal	0.6
Leather	Metal	0.4
Leather	Wood	0.4
Nylon	Nylon	0.25
Acrylic	Acrylic	0.6
Rubber	Rubber	1.16
Rubber	Wood	0.5
Skin	Metals	0.9
Wood	Wood	0.3
Wood	Metal	0.4
CALCULATIONS :-
F = µmg

hence, by Observing the table we can see that the coefficient of friction = 0.4

F = 0.4 x 0.4 x 9.81 = 1.5696 N

Torque = FD/2

Diameter = 10 cm = 0.1 m

Torque = 1.5696 x 0.1/2 = 0.07848 Nm

Safety factor (FOS) = 1.5

Final Torque = 1.5 x 0.07848 = 0.11772 Nm

as we know ; 1 Nm = 10.1971kg - cm

Therefore, 0.11772 Nm= 0.11772 x 10.1971 = 1.2004 kg-cm

Now, by looking at the table we'll need a motor of 100 Rpm

2.) ADAPTER SIZING :-
WE NEED ADAPTOR FOR TWO MAJOR PARTS :-
i) For 1 DC motor a 12V adapter is required.

ii) For Arduino, PIR Sensor & LED: 5V, 2A Adapter is required.

ADAPTOR SIZING TABLE :-
SL NO.	COMPONENTS	CAPACITY	QUANTITY	TOTAL CAPACITY
1.	Arduino	5V,100 mA	3	300 mA
2.	DC Motor	12V,300 mA	1	300 mA
3.	LED	5V,30 mA	2	60 mA
4.	PIR Sensor	5V,60 mA	3	180 mA
STANDARD ADAPTOR SIZES IN MARKET :-
ADAPTOR VOLTAGE	CURRENT RATINGS
12V	0.5 A
12 V	1 A
12 V	2 A
5 V	1 A
5 V	1.5 A
5 V	2 A
5 V	2.5 A
5 V	3 A
TOTAL RATINGS :-
VOLTAGE RATINGS	CURRENT RATINGS
12 V	300 mA = 0.30 A
5 V	540 mA = 0.54 A
APPLYING FACTOR OF SAFETY (FOS) :-
FOS = 1.2

VOLTAGE RATINGS	CURRENT RATINGS
12 V	0.3 x 1.2 A = 0.36 A
5 V	0.54 x 1.2 A = 0.648 A
Hence we'll be using two adaptors of 12V,1A and 5V,1A .

