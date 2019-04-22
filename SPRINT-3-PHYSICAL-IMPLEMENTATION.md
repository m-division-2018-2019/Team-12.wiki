# MOVEMENT UNIT 
### FABRICATION PLAN
We needed 4 dc motors overall for the movement of the robot in all the directions and had to fix it with the chasis as per we had planned so we drilled holes in clamp to fix the DC motors to chasis and wheels to DC motors 
### INTERACTION ASPECT DETAILS
At the first attempt when we tried to move the robot we had taken the dc motors of different rpm than we required so the robot was not moving properly then we team mates discussed and then came to know the dc motor of correct rpm and fixed it to thr robot 
### PROGRAM
int in1=7;

/*1 2 3 and 4 are for movement whereas 5 and 6 are for blade and 7 and 8for hammer*/

int in2=8;

int in3=9;

int in4=10;

void forward()

{

    digitalWrite(in1,HIGH);

    digitalWrite(in2,LOW);

    digitalWrite(in3,HIGH);

    digitalWrite(in4,LOW);

}

void backward()

{

    digitalWrite(in1,LOW);

    digitalWrite(in2,HIGH);

    digitalWrite(in3,LOW);

    digitalWrite(in4,HIGH);

}

void left()

{

    digitalWrite(in1,HIGH);

    digitalWrite(in2,LOW);

    digitalWrite(in3,LOW);

    digitalWrite(in4,LOW);

}

void right()

{

    digitalWrite(in1,LOW);

    digitalWrite(in2,LOW);

    digitalWrite(in3,HIGH);

    digitalWrite(in4,LOW);

}

void loop()

{
   
    while(Serial.available())
    {
        char data=Serial.read();
        if(data=='F')
        {
         
            forward();
         }
        else if(data=='B')
        {
            
            backward();
        }
        else if (data=='R')
        {
            
            right();
        }
        else if (data=='L')
        {
            left();
            }
  
        else if(data=='S')
          { 
            stop();
           } 
        else if(data=='W')
        {
          Bladeon();
        }
         else if(data=='w')
        {
          Bladeoff();
        }
        else if(data=='U')
        {
          Hammeron();
        }
        else if(data=='u')
        {
          Hammeroff();
        }
}
    } 
### BUILT SUBSYSTEM PHOTO
![](https://raw.githubusercontent.com/m-division-2018-2019/Team-12/master/IMG-20190420-WA0002.jpg)
# TESTING PHASE
### FUNCTIONALITY TEST REPORT 
The robot is perfectly moving left ,right  backward, and forward as we wanted it move. We showed the movement unit working to our guide and our guide accepted that the bot was properly working.We showed the working of movement part on april 1.

# BILL OF MATERIAL
![](https://raw.githubusercontent.com/m-division-2018-2019/Team-12/master/IMG-20190420-WA0008.jpg)