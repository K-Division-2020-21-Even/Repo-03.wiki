#  Motor Sizing 
* Force = mass* acceleration due to gravity
      * =m*9.8

 * Approximate weight of 4 DC motor=375*4gm=1500gm 

* Approximate weight of 3 Servo motor=3*9gm=27gm

* Total mass (including all components) =2500gm=2.5kg

* Force=2.5*9.8=24.5N

* Torque=Force*Perpendicular distance
  * perpendicular distance=5 cm
  * Torque =24.5*5=122.5Ncm
  * Torque=Torque/4 =30.625Ncm=3.12Kg-cm
 
## So motor will be chosen of 30rpm

* Power=(2*pi*N*Torque)/60
     *  =(2*3.14*30*122.5)/60
     * =384.65watt

*  Selection of Adapter
* From the specifications, load current for 30rpm DC motor is 300mA at 12V
 *  Number of DC motor used=4
 *  current required =300*4=1200mA

### * Other components used:
 * Arduino Uno R3
 * Buzzer 
 * LED
 * PIR sensor

* Factor of safety=1.2
* Total current at 12V is 1200*1.2=1440mA
## * So adapter will be chosen of 12v 2A 