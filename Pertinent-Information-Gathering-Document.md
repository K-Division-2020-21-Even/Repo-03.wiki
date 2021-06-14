## Getting Started with Gesture Controlled Bot Project
  
This project aims to build a hand gesture controlled robot that can be used in hospitals, shops, hotels, homes, etc., where contact-less delivery is necessary so that social distancing is strictly followed amid the Covid-19 situation.

### Overview of the Project

The Initiation step toward Achieving the given project involves Gathering of the Relevant Information related to this project 
from Searching through internet, YouTube videos, journals, patents, books, local shops and online sites 
and collect information about existing products.

Gesture Controlled Car is a robot which can be controlled by simple human gestures. The user just needs to
wear a gesture device in which a sensor is included. The sensor will record the movement of hand in a specific direction
which will result in the motion of the robot in the respective directions. The robot and the Gesture instrument are connected
wirelessly through radio waves. User can interact with the robot in a more friendly way due to the wireless communication.
 It will allow user to control the forward, backward, leftward and
rightward movements, while using the same accelerometer sensor to control the throttle of the car. 
![Gesture Controlled Bot](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)

## Why Gesture Controlled Bot-
Robots Can Be Designed Considering Different Types of Controlling Methods like Keypad Controlling,Voice Command Controlling,Gesture Controlling etc.
Keypad/Joystick Controlling is Not Easy To Operate for the Users as it Involves Various Buttons to Control the Robot,Voice Command Robots are Not Efficient as it failed to mandate the robots because of modulation and varying  frequency.So there is need for vision based interface over speech recognition.Hence Considering the Above Parameters,Gesture Controlled Robot is the Best Method to Design the Robots.

## Working Of Gesture Controlled Bot:
This project basically contains two circuits, a transmitter circuit and a receiver circuit. The hand gestures are converted into electrical signals by the MPU6050 accelerometer sensor, and the Arduino Nano processes the incoming signals and sends it to the RF transmitter. In the receiving end, these signals are received by the RF receiver and sent to the Arduino Uno for decoding. The Arduino Uno, on receiving the signals, actuates the motors via the motor driver.

## Block Diagram of Hand Gesture Controlled Robot
The following images show the simple block diagram of Hand Gesture Controlled Robot for both Transmitter and Receiver Parts.

### Transmitter Block Diagram
![Transmitter Block Diagram](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-4.jpg)

### Receiver Block Diagram
![Receiver Block Diagram](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-5.jpg)

## Components 
 ### For Transmitter Section:-
* Arduino Nano
*  434MHz RF Transmitter
*  HT-12E Encoder IC
* MPU6050 Accelerometer/Gyroscope Sensor
* 750KΩ Resistor

### For Receiver Section:-
* L293D Motor Driver IC
* HT-12D Decoder IC
* 434 MHz RF Receiver
* LED
* 4 Geared Motors with Wheels
* Robot Chassis

### ## Some Applications of Gesture Controlled Bot is:
1. The applications are huge, they can be used by physically challenged people to navigate their robot around space.
1. Wireless controlled robots are very useful in many applications like remote surveillance, military etc.
1. In This Pandemic Situation,The Gesture Controlled Bot can also be used in Hospitals to Carry Food,Medicines to Reach Patients Contactlessly.
1. Hand gesture controlled industrial grade robotic arms can be developed.

## Objective of the Project
### Gesture Controlled Bot in Hospitals:
The Bot can be operated  by  gesture of hands, helping medical personnel avoid unnecessary vulnerability. The prototype has been tested to carry a load of 1.5-2 kg around wards, delivering essentials which can be modified as per requirements.Many Doctors and nurses around the world getting infected despite protective gears. Reducing human contact inside Covid-19 ward can help corona warriors to stay safe from getting infected and avoid cross contamination within the ward.”

## Constraints of the Project
* The Robot Can only Deliever the Medicine,Food Supplies to the Patients in the word without Human Contact,But it doesn,t Connect Emotionally with the Patients to Understand their Pain & Gains.
* It will Carry only Limited Amount of Weight at a Time.
* It will Traverse only in Horizontal Direction,Neither it Climb Up Nor Climb down the Steps.
* It will Have a Certain set of Range , Upto which only it works on Gestures.Once it Cross the range,It Doesn't Recieve any Gesture Signals.


Referred Video Links are Mentioned in the Table given below:-


Sl.No|Video Links|
|----|---------------------------------------------------------------------------------------------|
| 1 |https://youtu.be/Xz0gZCVxGnw|
|2  |   https://youtu.be/MVC4YAT2dNs     |
|3  |      https://www.youtube.com/watch?v=n5UGB0S4qHQ  |
|4  |   https://www.youtube.com/watch?v=ifcIrTVrGHw  |
|5  |        https://www.youtube.com/watch?v=GWaY_ezwz6M|


Reference:
1. ijsdr.org/papers/IJSDR1805055.pdf
1. https://www.slideshare.net/sauravkumarmourya/gesture-control-car-75637265
1. https://www.thehindubusinessline.com/news/science/start-up-rodeso-develops-gesture-controlled-robot-astra-for-remote-use-in-covid-hazardous-environment/article32427665.ece
1. https://create.arduino.cc/projecthub/357221/gesture-controlled-robot-74c5a5
1. https://www.electronicshub.org/hand-gesture-controlled-robot/