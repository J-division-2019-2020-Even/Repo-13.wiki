#include<Servo.h>

#include<SoftwareSerial.h>

#define relay1 12 //Pin1 for relay

#define relay2 11 //Pin2 for relay

#define bluetooth_mod 8 //Bluetooth module for user input

Servo servo_pickle; //Servo motor for Pickle

Servo servo_chutney; // Servo motor for  chutney

int pos_pickle=0; //Position of Servo for pickle 

int pos_chutney=0; //Position of servo for chutney

String user_choice; //User input for chutney or pickle

void setup() {

  // put your setup code here, to run once:

  Serial.begin(38400); // Default communication rate of the Bluetooth module

  pinMode(relay1,OUTPUT); 

  pinMode(relay2,OUTPUT); 

  servo_pickle.attach(10);

  servo_chutney.attach(9);

  pinMode(bluetooth_mod,INPUT);  

  screw_stop(); //Power off the DC motor at the start

}

void loop() {
 
 // put your main code here, to run repeatedly:
  
 if(Serial.available()>0)

{
  user_choice=Serial.readString();

  if(user_choice=="ChutneyStart") //Start Servo motor to open the valve of Chutney for 5 seconds

  { pos_chutney=120;

    servo_chutney.write(pos_chutney); 

    delay(5000);

    pos_chutney=0;

    servo_chutney.write(pos_chutney); 

  }

   else if(user_choice=="pickleStart") //Start Servo motor to open the valve of pickle

  { pos_pickle=120;

    servo_pickle.write(pos_pickle);

    screwAntiClockwise();  

    delay(5000);

    //Close the Valve

    pos_pickle=0;

    servo_pickle.write(pos_pickle);

    screwClockwise();

    delay(5000);

  }

  }

}

//Function to rotate the screw mechanism downwards

void screwAntiClockwise()

 {  

    //Anticlockwise rotation

    digitalWrite(12,HIGH);

    digitalWrite(11,LOW);

 }
 
 void screwClockwise()

 {

    //clockwise rotation

    digitalWrite(12,LOW);

    digitalWrite(11,HIGH);

 }

 void screw_stop()

 {

    digitalWrite(12,LOW);

    digitalWrite(11,HIGH);

 }