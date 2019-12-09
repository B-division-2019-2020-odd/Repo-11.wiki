## Building Phase

### Sub-System Name

Dispense Unit

### Fabrication Plan

Acrylic Sheet, Nylon Rod, and Bandage Cloth for making Conveyer Belt.

### Interaction Aspect Details

When a coupon of any color(particularly RED, GREEN, BLUE) is inserted into the machine, the color sensor scans the colour of the coupon and gives the signals to the Arduino, then Ardunio makes the particular DC Motor to run for 1.8 seconds and makes the particular conveyer belt to push the desired product.
 
### Program

const int s0 = 8;  
const int s1 = 9;  
const int s2 = 12;  
const int s3 = 11;  
const int out = 10;   
int redLed = 2;  
int greenLed = 3;  
int blueLed = 4;
int red = 0;  
int green = 0;  
int blue = 0;
int pos=0;      
void setup()   
{  
  Serial.begin(9600); 
  pinMode(s0, OUTPUT);  
  pinMode(s1, OUTPUT);  
  pinMode(s2, OUTPUT);  
  pinMode(s3, OUTPUT);  
  pinMode(out, INPUT);  
  pinMode(redLed, OUTPUT);  
  pinMode(greenLed, OUTPUT);  
  pinMode(blueLed, OUTPUT);
  pinMode(22,OUTPUT);
  pinMode(23,OUTPUT);
  pinMode(24,OUTPUT);
  pinMode(25,OUTPUT);
  pinMode(26,OUTPUT);
  pinMode(27,OUTPUT);
  digitalWrite(s0, HIGH);  
  digitalWrite(s1, HIGH);
}  
    
void loop() 
{  
 color(); 
  Serial.print("R Intensity:");  
  Serial.print(red, DEC);  
  Serial.print(" G Intensity: ");  
  Serial.print(green, DEC);  
  Serial.print(" B Intensity : ");  
  Serial.print(blue, DEC);   
  delay(100); 
  if (red < blue && red < green && red < 20)
  {  
   Serial.println(" - (Red Color)");  
   digitalWrite(redLed, HIGH); 
   digitalWrite(greenLed, LOW);  
   digitalWrite(blueLed, LOW);  
   digitalWrite(22,LOW);
   digitalWrite(23,LOW);
   delay(1800);
  }  

  else if (blue < red && blue < green && blue  )   
  {  
   Serial.println(" - (Blue Color)");  
   digitalWrite(redLed, LOW);  
   digitalWrite(greenLed, LOW);  
   digitalWrite(blueLed, HIGH);
   digitalWrite(24,HIGH);
   digitalWrite(25,LOW);
   delay(1800);
  }  

  else if (green < red && green < blue && green  )  
  {  
   Serial.println(" - (Green Color)");  
   digitalWrite(redLed, LOW);  
   digitalWrite(greenLed, HIGH);
   digitalWrite(blueLed, LOW);
   digitalWrite(26,HIGH);
   digitalWrite(27,LOW);
   delay(1800);  
  }  
  else
  {
  Serial.println();    
  digitalWrite(redLed, LOW);  
  digitalWrite(greenLed, LOW);  
  digitalWrite(blueLed, LOW);
  digitalWrite(22,HIGH); 
  digitalWrite(23,HIGH);
  digitalWrite(24,LOW);
  digitalWrite(25,LOW);
  digitalWrite(26,LOW);
  digitalWrite(27,LOW);
  }
 }  
    
void color()  
{    
  digitalWrite(s2, LOW);  
  digitalWrite(s3, LOW);  
  //count OUT, pRed, RED  
  red = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);  
  digitalWrite(s3, HIGH);  
  //count OUT, pBLUE, BLUE  
  blue = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);  
  digitalWrite(s2, HIGH);  
  //count OUT, pGreen, GREEN  
  green = pulseIn(out, digitalRead(out) == HIGH ? LOW : HIGH);  
}

### Built sub system image

![](https://github.com/B-division-2019-2020-odd/Repo-11/blob/master/Screenshot%20(55).png?raw=true)