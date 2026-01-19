// DC Motor Control with IR Sensor

int in1 = 5;        // Motor input pin 1
int in2 = 18;        // Motor input pin 2
int irSensor =4;   // IR sensor output pin

void setup()
{
    pinMode(in1, OUTPUT);
    pinMode(in2, OUTPUT);
    pinMode(irSensor, INPUT);

    // Motor initially OFF
    digitalWrite(in1, LOW);
    digitalWrite(in2, LOW);
}

void loop()
{
    int sensorValue = digitalRead(irSensor);

    // Object detected
    if (sensorValue == LOW)
    {
        // Motor rotates forward
        digitalWrite(in1, HIGH);
        digitalWrite(in2, LOW);
        delay(2000);
    }
    else
    {
        // Motor stops
        digitalWrite(in1, LOW);
        digitalWrite(in2, LOW);
        // delay(1000);
    }
}