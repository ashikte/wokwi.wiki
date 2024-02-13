Welcome to the wokwi wiki!

https://github.com/ashikte/wokwi/assets/159111154/5c37ce13-2e78-4245-9e88-39db04231403

void setup() 
{
  for(int i=10;i<=13;i++)
{
 pinMode(i, OUTPUT);
}
}
void loop()
{
 for(int i=10;i<=13;i++)
  {digitalWrite(i, HIGH);
  delay(500);
  digitalWrite(i, LOW);}
}  