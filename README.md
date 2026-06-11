#define sensorPin 34
#define relayPin 26

void setup()
{
  pinMode(relayPin, OUTPUT);
  Serial.begin(115200);
}

void loop()
{
  int moisture = analogRead(sensorPin);

  Serial.println(moisture);

  if(moisture > 2500)
  {
    digitalWrite(relayPin, HIGH);
    Serial.println("Pump ON");
  }
  else
  {
    digitalWrite(relayPin, LOW);
    Serial.println("Pump OFF");
  }

  delay(1000);
}
