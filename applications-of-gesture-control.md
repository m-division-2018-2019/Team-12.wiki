# Applications of gesture controll
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR3OGN37nPLYQ6bWPo4A_yjRSuKKiFUN5YMSEo4xf8qpZ6nT80RrQ)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTVCIRYf0ANf34HA9zhZeyqQxlJNjaPLq4BPe_TuzqTXDcXHl7Y)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRJBhuKhcEOS1lzPnlKtwt1au-JyFq8k46xWAi7u6_vKu8aN5Yj)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTSYcIDsRHpF9W9KOFgER3Ni8DmfaKNQADhWSyxJdZpGM1KAYVG)

***

## Introduction 
A gesture controlled robot is controlled by using hand in place of any other method like buttons or joystick. Here one only needs to move hand to control the robot. A transmitting device is used in your hand which contains RF Transmitter and accelero-meter. This will transmit command to robot so that it can do the required task like moving forward, reverse, turning left, turning right and stop. All these tasks will be performed by using hand gesture.
Direct control via hand posture and head gesture is immediate, but limited in the number of choices. The researchers use special gloves or headsets with micro controllers to detect these gestures. As the technology moves on, body gesture and finger point movement are introduced to the gesture controls.

***

### GESTURE CONTROLLED LOCK
![](https://hackster.imgix.net/uploads/attachments/370478/ffvml5jj8uh22pt_medium_YnRYiuICV8.jpg?auto=compress%2Cformat&w=400&h=300&fit=min)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|01.|gesture controlled lock|microcontroller,gesture sensor,RGB diffused common cathode|geared motor,adafruit standard LCD,resistor 1k ohm| This microcontroller gives signal to the robot to move in the preferred direction. The basic working principle of this robot set of the data signals of transmitting device readings to the microcontroller fitted in the robot.|A door  can be  reduced to  four basic  functions: Opening,  closing, locking  and un-locking. We diagramed these function as six different gestures: swiping horizontally, from left to right, and vice versa; swiping vertically up or down; and a circular gesture from left to right, and vice versa|The door system we use does not provide its current state to our control unit, thus it has  to be  tracked  with software.  In the  future, we  plan on  switching  to a  system providing this functionality, or integrate additional sensors that measure the state.|https://www.researchgate.net/publication/262602520_A_Gesture-Based_Door_Control_Using_Capacitive_Sensors|

***

### GESTURE CONTROLLED CAR
![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|02|gesture controlled car|Arduino uno, accelerometer, potentiometer|robot chasis,dc motor|Gesture controlled robot works on the principle of accelerometer which records hand movements and sends that data to the comparator which assigns proper voltage levels to the recorded movements. That information is then transferred to an encoder which makes it ready for RF transmission. On the receiving end information is received wirelessly via RF, decoded and then passed onto the microcontroller which takes various decisions based on the received information. |The purpose of project is to control a toy car using accelerometer sensors attached to a hand glove. The sensors are intended to replace the remote control that is generally used to run the car. It will allow us to control the forward and backward, and left and right movements, while using the same accelerometer sensor to control the throttle of the car|The on -board batteries occupy a lot of space and are also quite heavy|http://academicscience.co.in/admin/resources/project/paper/f201411261416991775.pdf|

***

### GESTURE CONTROL USE IN SURGERY 
![](https://zdnet2.cbsistatic.com/hub/i/r/2016/01/29/5c59c4ea-d0b8-4222-8f22-a694db88a6d7/resize/570x428/47e8ebf2aac85def8d2606ba459868ca/medical-images.jpg)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|03|gesture controlled interactions of surgeons in operation theatre|motion sensing device,DICOM viewer|-|The time spent on each interaction mode was measured using Techsmith Morae™. During the experiment, time markers are set at the beginning and end of each interaction mode. At the end of data acquisition, the Morae software reports the time spent per interaction mode.| main outcome was efficiency. It was operationalized as the time spent in seconds solving the scenarios in each interaction mode.| The study demonstrated that gesture-control worked better than oral instructions to a person, but not better than mouse usage.|https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4833285/|

***

### GESTURE CONTROLLED DRONES 
![](https://img.newatlas.com/dji-spark-update-1.jpg?auto=format%2Ccompress&ch=Width%2CDPR&fit=crop&h=347&q=60&rect=0%2C125%2C1619%2C910&w=616&s=6d6803e6a29f2e82f7051c01644eec91)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|04|gesture controlled drones|accelerometer sensor,arduino board, gps|BLDC motor,transmitter and receiver|The controller allows the quadcopter to mimic the orientation of the user’s hand. The user holds their hand out in front of them, parallel to the floor. When the hand is tilted in any direction, the quadcopter copies the motion and will tilt the same way. The amount of pitch and roll is limited by software, likely preventing the user from over-correcting and crashing the machine. The user can also raise or lower their hand to control the altitude of the copter|Firstly, drones are faster than human being and can work without breaks. Drones are cheaper and cost effective as it reduces the human resources needed for this task.Secondly, it is much more convenient for the soldiers to check for the potential threats in hostile terrains Thirdly, glove controller allows precise and instinctive ways to maneuver the complicated machine||https://acadpubl.eu/hub/2018-119-15/3/504.pdf|

***

### GESTURE CONTROLLED TV REMOTE
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTqd7yzePVEDVvBp3gofdcD7vjEOJrwuOV6KVVdcpm3AkXsPCgtcg)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|05|gesture controlled TV remote|skywriter HAT,general purpose transistor,resistor(10k ohm and 47.5 ohm),IR receiver|transmitters,receivers,recording keys|A simple gesture control is all it takes to access your favorite movies, sports, apps and other Smart Content in Samsung's Smart TV. Forget the remote and use your hands to control TV functions by swiping to navigate and grabbing to select. It's as smart as it is easy. Use Motion Control to change the channel, adjust the volume, move the pointer, and control other TV functions.|Hand gesture can be detected by controller that contains accelerometers to sense tilting and acceleration of movement. The basic purpose of this system is to provide a means to control electronic devices (capable of infrared communication) using hand gestures.|The applications we find most interesting involve 'sterile' applications, such as surgery or working in the kitchen, where it is desirable to have a system that users can use any type of object with and doesn’t involve touching things and cross-contaminating objects.|https://www.dailymail.co.uk/sciencetech/article-4940190/Scientists-develop-TV-gesture-control-system.html|

***

### GESTURE CONTROLLED TROLLY 
![](https://s3-ap-southeast-1.amazonaws.com/assets.skyfilabs.com/images/blog/smart_trolley-min.jpg)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|06|Automatic human follower Trolly|camera,raspberry pi,IR sensor| DC motor,motor driver|Whenever a human takes a trolley, the trolley will take picture using camera attached to it. Now through Image processing technique, the microcontroller will continuously compare the live image of the human image with the previously taken image through the camera. You will programme the microcontroller in such a way that whenever the human movement, the trolley also moves. This can be done by interfacing microcontroller with DC motors.|Nowadays in Metro cities, People face a lot of problem in supermarkets to buy things using trolleys. Every time we need to push the trolley to the bring the trolley to the place where the object required by us is present. Imagine that there is a trolley which will follow you continuously wherever you go to the malls and grocery stores and carry the things you buy. Through this project, you are going to build an Autonomous trolley which will follow the particular human using Image Processing.|Ambient light affects the colour detection thresholdPerformance recognition algorithm decreases when the distance is greater than 1.5 meters between the user and the camera.| https://www.skyfilabs.com/project-ideas/automatic-human-follower-trolley|

***

### GESTURE CONTROLLED MOUSE 
![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwi568aRqZ_gAhXTZCsKHc2hBq8QjRx6BAgBEAU&url=%2Furl%3Fsa%3Di%26source%3Dimages%26cd%3D%26ved%3D%26url%3Dhttps%253A%252F%252Ftechonomy.com%252F2013%252F07%252Fcould-leap-motion-gesture-control-mean-the-end-of-the-mouse%252F%26psig%3DAOvVaw12Ra6muHpoE0ApH_JrbEKD%26ust%3D1549274914335625&psig=AOvVaw12Ra6muHpoE0ApH_JrbEKD&ust=1549274914335625)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraints|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|7|Gesture Controlled Mouse(AirMouse)|Arduino(Leonard,Nano),Acceleromete(MPU6050),RFModul(ASK433),|Switch(Momentary,DPDT),Resistanc(10K),Battery,USB Cable|Gesture-controlled mouse works based on hand gesture.In this an accelerometer is used for measuring the tilt of hand in X and Y direction and moves the cursor according the tilt.In this two types of circuit are used, one is the transmitter circuit and other is the receiver circuit.Transmitter circuit makes use of MPU6050 series of accelerometer, which is connected to Arduino through I2C communication.The data is transferred to receiver Circuit using RF module, ASK433. Two switches are also used in transmitter circuit to work as Left Click and Right Click.In the receiver side an Arduino Leonardo is used. The purpose of using Arduino Leonardo is that it supports HID (Human Interface Device). HID allows us to control the mouse and Keyboard of our PC or Laptop|The purpose of the implemented solution is to control the mouse cursor by user hand gestures captured through a webcam.It is based on (HCI) Human control interface.|These Gesture-Controlled Mouseare not relevant with traditional input. On the user's side, these problems are to learn, to remember and to accurately execute gestures. The learning of multi-touch and single-touch gesture is very difficult and is not use friendly.|http://www.circuitstoday.com/gesture-controlled-mouse-air-mouse-using-arduino-accelerometer|

***


## gesture control smartwatch
![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwie396TyJ_gAhVBinAKHeiEAwIQjRx6BAgBEAU&url=%2Furl%3Fsa%3Di%26source%3Dimages%26cd%3D%26ved%3D%26url%3D%252Furl%253Fsa%253Di%2526source%253Dimages%2526cd%253D%2526ved%253D2ahUKEwjtx475x5_gAhXFMY8KHcmYDzsQjRx6BAgBEAU%2526url%253Dhttps%25253A%25252F%25252Fwww.geeky-gadgets.com%25252Faria-add-on-enables-gesture-control-for-your-smartwatch-25-05-2015%25252F%2526psig%253DAOvVaw0iflFYRPeAAeESTucz6lfg%2526ust%253D1549283079366356%26psig%3DAOvVaw0iflFYRPeAAeESTucz6lfg%26ust%3D1549283079366356&psig=AOvVaw0iflFYRPeAAeESTucz6lfg&ust=1549283079366356)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraint|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|8|gesture control smartwatch|Arduino(Leonard,Nano),Acceleromete(MPU6050),RFModul(ASK433),|Case, preferably water proof,Strap,Display, LCD or LED,Battery,Wireless adapter, likely blue tooth|The principle and applications of the proposed sensing method are introduced in this paper. The performance of the proposed method is evaluated in terms of linearity, repeatability, wear-comfort, etc., and is also verified by comparing it with an EMG signal and a motion sensor.|The muscular activity is detected by measuring the change of the air pressure in an air-bladder contacting the interested muscle(s). Since the change of the air pressure can be more robustly measured compared with the change of electric signals appeared on the skin, the proposed sensing method is useful for mobile devices due to its great signal-to-noise ratio (SNR) and fast response time|The ability of computers to recognize hand gestures visually is essential for progress in human–computer interaction. Gesture recognition has applications ranging from sign language to medical assistance to virtual reality. However, gesture recognition is extremely challenging not only because of its diverse contexts, multiple interpretations, and spatio-temporal variations but also because of the complex non-rigid properties of the hand. This study surveys major constraints on vision-based gesture recognition occurring in detection and pre-processing, representation and feature extraction, and recognition|https://support.getmyo.com/hc/en-us/articles/202648103-Myo-Gesture-Control-Armband-tech-specs|

***

## gesture control wheelchair
![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwjHl-S7laDgAhVLf30KHRWVBIIQjRx6BAgBEAU&url=https%3A%2F%2Fgiphy.com%2Fgifs%2Fwheelchair-9TvGnIecBCSJy&psig=AOvVaw1an1cwsJ7F0sWHl6ndBAz1&ust=1549304014362706)

|sl no.|applications|electrical components|mechanical components|principle|objectives|constraint|links|
|------|------------|---------------------|---------------------|---------|----------|-----------|-----|
|9|gesture control wheelchair|Arduino IDE,Accelerometer Sensor,Ultrasonic Sensor,Motor Driver and DC Motor|wheels and chair|Wheel chair is the best assistive device used by elder and disabled people. The driving and controlling of traditional wheel chair are much harder task.Our aim is to build a low cost and powerful wheel chair which helps the handicapped people to travel without depending others.Introducing a prototype of cost effective electronic gesture based wheel chair.Easy to operate, because this wheel chair can operated even by a user without palm|Automated wheel chair can be used to help handicapped people, especially those who are not able to move.The system was successfully implemented to move the wheel chair Left, Right, Forward, Backward or Stay in the same position|Automated wheel chair can be operated by a wireless remote which can reduce the wiring arrangements.Instead of using acceleration motion we can use eye retina using optical sensor to move wheel chair accordingly.We can use voice command IC’s to interface our voice signal with micro-controller. This system can be extended by including GSM which sends an SMS during emergency.Research are going on development of handicap wheel chair using nervous system of human|https://circuitdigest.com/microcontroller-projects/accelerometer-based-hand-gesture-controlled-robot-using-arduino|

