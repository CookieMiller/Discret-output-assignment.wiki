Discret output assignement: 

//Define each LED with it's corresponding PIN 
int Led1=13;
int Led2=11;
int Led3=9;
int Led4=7;
int Led5=5;
int Led6=3;

void setup()
{
  pinMode(Led1, OUTPUT); // Define the PINs as outputs
  pinMode(Led2, OUTPUT);
  pinMode(Led3, OUTPUT);
  pinMode(Led4, OUTPUT);
  pinMode(Led5, OUTPUT);
  pinMode(Led6, OUTPUT);
}

void loop()
{
  // Rolling LED
  digitalWrite(Led1, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led1, LOW);
  delay(1000); 
  digitalWrite(Led2, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led2, LOW);
  delay(1000); 
  digitalWrite(Led3, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led3, LOW);
  delay(1000); 
  digitalWrite(Led4, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led4, LOW);
  delay(1000); 
  
  //Bouncing LED 
  digitalWrite(Led1, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led1, LOW);
  delay(1000); 
  digitalWrite(Led2, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led2, LOW);
  delay(1000); 
  digitalWrite(Led3, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led3, LOW);
  delay(1000); 
  digitalWrite(Led4, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led4, LOW);
  delay(1000); 
    digitalWrite(Led3, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led3, LOW);
  delay(1000);
    digitalWrite(Led2, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led2, LOW);
  delay(1000);
  
  //Negative Rolling LED
  digitalWrite(Led1, LOW); // LED off
  digitalWrite(Led2, HIGH); // LED on
  digitalWrite(Led3, HIGH);
  digitalWrite(Led4, HIGH);
  delay(1000);// Wait for1000 millisecond(s)
  digitalWrite(Led1,HIGH);
  digitalWrite(Led2, LOW);
  delay (1000);
  digitalWrite(Led2,HIGH);
  digitalWrite(Led3,LOW);
  delay(1000);
  digitalWrite(Led4,LOW);
  digitalWrite(Led3,HIGH);
  delay(1000);
  
  // Vu metre
  digitalWrite(Led1, HIGH);
  delay(1000); // Wait for 1000 millisecond(s) 
  digitalWrite(Led2, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led3, HIGH);
  delay(1000); // Wait for 1000 millisecond(s) 
  digitalWrite(Led4, HIGH);
  delay(1000); // Wait for 1000 millisecond(s) 
  digitalWrite(Led1, LOW);
  digitalWrite(Led2, LOW);
  digitalWrite(Led3, LOW);
  digitalWrite(Led4, LOW);
  delay(1000);
  
  // "V"
  digitalWrite(Led1, LOW);
  digitalWrite(Led2, LOW);
  digitalWrite(Led3, LOW);
  digitalWrite(Led4, LOW);
  digitalWrite(Led5, LOW);
  digitalWrite(Led6, LOW);
  delay(1000);// Wait for 1000 millisecond(s)
  digitalWrite(Led1, HIGH);
  digitalWrite(Led6, HIGH);
  delay(1000); // Wait for 1000 millisecond(s) 
  digitalWrite(Led1, LOW);
  digitalWrite(Led6, LOW);
  digitalWrite(Led2, HIGH);
  digitalWrite(Led5, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  digitalWrite(Led2, LOW);
  digitalWrite(Led5, LOW);
  digitalWrite(Led3, HIGH); 
  digitalWrite(Led4, HIGH);
  delay(1000); // Wait for 1000 millisecond(s)
  
  // Negative "V"
  digitalWrite(Led1, LOW);
  digitalWrite(Led2, HIGH);
  digitalWrite(Led3, HIGH);
  digitalWrite(Led4, HIGH);
  delay(1000);// Wait for 1000 millisecond(s)
  digitalWrite(Led1,HIGH);
  digitalWrite(Led2, LOW);
  delay (1000);
  digitalWrite(Led2,HIGH);
  digitalWrite(Led3,LOW);
  delay(1000);
  digitalWrite(Led4,LOW);
  digitalWrite(Led3,HIGH);
  delay(1000);
  
}
