# Description of the Lab

[Demo Video](https://www.youtube.com/watch?v=rhjpSdGUoSg)

**Background:** This lab requires us to make a system that can catch a ping pong ball and make a sound. Furthermore, the system can launch back the ball when press a button.

**Main Idea:** To catch the ping pong ball, I need a sensor to detect the ball once it is in the container. So I choose photo resistor to be the sensor because photo resistor is sensitive to the light, once the ball touches the surface of the resistor, it will hardly feel the light, and its voltage reading will change immediately. I will set an initial voltage value   of the case that there is nothing on the photo resistor. Once the voltage reading is greater than the initial value, it means   photo resistor feels "darkness", which also means the ball is caught. And at the same time, I will use a buzzer to make a sound. Then I decide to make a box that can hold the ping pong ball. In the middle of the box, I cut a hole to let the photo resistor to be out. That would be the system to catch the ball. To make the system launch the ball back, I think I need to use a servo motor because servo motor can be served as an arm to rotate the box in some degree as long as I use a stick to connect the box to the spindle of the motor. By this way, the box can be turned up and the ball in it will fall off. 

**Code:**

    #include <Servo.h>
    int photoR=A0;
    int buzzer=6;
    Servo myservo;  // create servo object to control a servo 
                // a maximum of eight servo objects can be created 
    int pos = 0;    // variable to store the servo position 
    int button = 2;  // The button will be on Pin 2


    void setup() 
    { 
      pinMode(photoR,INPUT);
      pinMode(buzzer,OUTPUT);
      pinMode(pos, OUTPUT);
      pinMode(button, INPUT); 
      Serial.begin(9600);
      myservo.attach(9);  // attaches the servo on pin 9 to the servo object
      digitalWrite (button, LOW);
    } 

    void loop() 
    { 
      int voltage=analogRead(photoR);
      Serial.println(voltage);
      if(voltage>=980)
      {
        buzz(50);
       if (digitalRead(button) == LOW)
      for(pos = 0; pos < 90; pos += 90)  // goes from 0 degrees to 90 degrees 
      {                                  // in steps of  degree 
        myservo.write(pos);              // tell servo to go to position in variable 'pos'                                   
      } 
      }
       if (digitalRead(button) == HIGH) 
       for(pos = 90; pos>=90; pos-=90)     // goes from 90 degrees to 0 degrees 
      {                                
        myservo.write(pos);              // tell servo to go to position in variable 'pos' 
        delay(50);                             // waits 50ms for the servo to reach the position 
      }
    }
    void buzz(unsigned char time)
     {
        analogWrite(buzzer,170);
        delay(time);
        analogWrite(buzzer,0);
        delay(time);
      }