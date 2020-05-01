###PROGRAMME
[3:39 PM, 4/27/2020] Sneha bvb: byte rows[]= {11,10,9,8};
byte columns[]= {7,6,5,4};
int button = 0;// variable for the button
int antState = 0;// variable for the anterior state of the button
int buttonOff = 0;// 0 = dc motor ON, 1 = dc motor OFF
int button_rgb=3;
int push;
char getkey()
{
  char keys[4][4]
  {
    {'1','2','3','I'},
    {'4','I','I','I'},
    {'I','I','I','I'},
    {'I','I','I','I'}
  };
  char k='\0';
  for(int r=0;r<4;r++)
  {
    digitalWrite(rows[r],LOW);
    for(int c=0;c<4;c++)
    {
      if(digitalRead(columns[c])== LOW)
      {
        k=keys[r][c];
        break;
      }
    }
    digitalWrite(rows[r],HIGH);
    if(k)
    {
      break;
    }
  }
  return k;
}
char getkeyonce()
{
  static char lastVal = '\0';
  static unsigned long m = 0;
  char val =getkey();
  if(lastVal!= val && millis() > (m+100))
  {
    lastVal=val;
    m = millis();
    return lastVal;
  }
  return '\0';
}
void setup()
{
 pinMode(12,INPUT);// BUTTON as INPUT
 pinMode(2,OUTPUT);// DC MOTOR as OUTPUT
  pinMode(11, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(button_rgb,INPUT);
 for(int i=0;i<4;i++)
 {
   pinMode(rows[i],OUTPUT);
   pinMode(columns[i],INPUT_PULLUP);
   
   digitalWrite(rows[i],HIGH);
 }
  Serial.begin(9600);
}

void loop()
{
  char k= getkeyonce();
  if(k)
  {
    Serial.println(k);
  }
  
 // delay(1000); 
  int button = digitalRead(12);// reading the state of the button
  
  if((button == LOW) && (antState == HIGH)){
    buttonOff = 1 - buttonOff;
  }
  
  antState = button;// reads the actual value 
  
  if(buttonOff == 1){
    digitalWrite(2,HIGH); 
  }
  else {
    digitalWrite(2, LOW);
  }
   push=digitalRead(button_rgb);
  if(push==LOW){
  analogWrite(11, 255);
  analogWrite(10, 0);
  analogWrite(9, 0);

  delay(100); // Wait for 1000 millisecond(s)
  analogWrite(11, 51);
  analogWrite(10, 102);
  analogWrite(9, 255);

  delay(100); // Wait for 1000 millisecond(s)
  analogWrite(11, 51);
  analogWrite(10, 255);
  analogWrite(9, 51);
  delay(100); // Wait for 1000 millisecond(s)

  analogWrite(11, 255);
  analogWrite(10, 255);
  analogWrite(9, 255);

  delay(100); // Wait for 1000 millisecond(s)
  }
  else if(push==HIGH){
  analogWrite(11, 255);
  analogWrite(10, 0);
  analogWrite(9, 0);
    if(k=='1'){
    Serial.println("YOU WIN!!!");
    }
    else if(k=='2'||k=='3'||k=='4'||k=='I'){
   Serial.println("YOU LOOSE");
    }
   delay(10000); // Wait for 1000 millisecond(s)
   
  }
}