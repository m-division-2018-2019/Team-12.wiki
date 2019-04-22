# ATTACKING UNIT 
### FABRICATION PLAN 
The objects we used for attacking unit were hammer and blade though the objects did not need any fabrication but to fix the blade into the chasis we had to drill a hole in the chasis and holes in clamp had to be drilled to fix  the hammer into the upper part of the robot 
### INTERACTION ASPECT DETAILS
We were not sure of what rpm DC motors to be used so we interacted with our guide and came to know that Johnson motor could be very effective for blades and a DC motor of 60 rpm could be enough for hammer to work properly 
### PROGRAM
int in5=3;

int in6=4;

int in7=26;

int in8=28;

void Bladeon()

{

  digitalWrite(in5,HIGH);

  digitalWrite(in6,LOW); 

}

void Bladeoff()

{

  digitalWrite(in5,LOW);

  digitalWrite(in6,LOW);
 
}

void Hammeron() 

{

  digitalWrite(in8,HIGH);

  digitalWrite(in7,LOW);

  delay(500);

  digitalWrite(in7,HIGH);

  digitalWrite(in8,LOW);

  delay(1000);

}
 
void Hammeroff()

{
  digitalWrite(in8,LOW);

  digitalWrite(in7,LOW);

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
![](https://raw.githubusercontent.com/m-division-2018-2019/Team-12/master/IMG-20190420-WA0003.jpg)

# TESTING PHASE
### FUNCTIONALITY TEST REPORT
The hammer and blade were properly working as planned. We showed the working of hammer and blade for our guide and he agreed to the working of the defensive parts.We showed the working of the hammer and blade on april 5.

# BILL OF MATERIAL
![](https://raw.githubusercontent.com/m-division-2018-2019/Team-12/master/IMG-20190420-WA0008.jpg)