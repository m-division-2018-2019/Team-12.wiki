# MOVEMENT UNIT 
### FABRICATION PLAN 
### INTERACTION ASPECT DETAILS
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
# TESTING PHASE
### FUNCTIONALITY TEST REPORT 