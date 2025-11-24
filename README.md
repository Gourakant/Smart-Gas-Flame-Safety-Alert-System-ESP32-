# Smart-Gas-Flame-Safety-Alert-System-ESP32-
#define BLYNK_TEMPLATE_ID "TMPL6aRRZneCD"
#define BLYNK_TEMPLATE_NAME "Gas and Flame Alert System"
#define BLYNK_AUTH_TOKEN "OG3g31C8RAZI7s-sRohrn0aKc_-mHyuT"

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

char ssid[] = "Redmi 14C";
char pass[] = "000000009";

// Gas sensors
const int MQ2_PIN1 = 34;
const int MQ2_PIN2 = 35;
const int THRESHOLD1 = 220;
const int THRESHOLD2 = 900;

// Flame sensors
const int FLAME1_PIN = 12;
const int FLAME2_PIN = 14;
const int FLAME_ACTIVE = LOW;

// LEDs
const int GREEN_LED = 25;
const int RED_LED = 26;

// Buzzer
const int BUZZER_PIN = 27;

// Timer for Blynk
BlynkTimer timer;

// FUNCTION: Send data to Blynk ONLY if connected
void sendToBlynk()
{
  if (WiFi.status() == WL_CONNECTED)
  {
    Blynk.run();
  }
}

void setup()
{
  Serial.begin(115200);

  pinMode(MQ2_PIN1, INPUT);
  pinMode(MQ2_PIN2, INPUT);
  pinMode(FLAME1_PIN, INPUT);
  pinMode(FLAME2_PIN, INPUT);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  WiFi.begin(ssid, pass);
  Serial.println("Connecting to WiFi...");

  // Try to connect to WiFi for 5 seconds
  unsigned long startAttempt = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - startAttempt < 5000)
  {
    delay(200);
    Serial.print(".");
  }

  if (WiFi.status() == WL_CONNECTED)
  {
    Serial.println("\nWiFi Connected!");
    Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  }
  else
  {
    Serial.println("\nWiFi not connected. Running offline mode.");
  }

  // Blynk timer (runs every 1 second)
  timer.setInterval(1000L, sendToBlynk);
}

void loop()
{
  timer.run();

  int gas1 = analogRead(MQ2_PIN1);
  int gas2 = analogRead(MQ2_PIN2);
  int flame1 = digitalRead(FLAME1_PIN);
  int flame2 = digitalRead(FLAME2_PIN);

  bool gasDetected = (gas1 > THRESHOLD1) || (gas2 > THRESHOLD2);
  bool flameDetected = (flame1 == FLAME_ACTIVE) || (flame2 == FLAME_ACTIVE);

  String statusMessage = "Normal";

  if (gasDetected && flameDetected)
  {
    statusMessage = "Gas + Flame Detected";
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(RED_LED, HIGH);
    beepPattern(3);
  }
  else if (gasDetected)
  {
    statusMessage = "Gas Detected";
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(RED_LED, HIGH);
    beepPattern(1);
  }
  else if (flameDetected)
  {
    statusMessage = "Flame Detected";
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(RED_LED, HIGH);
    beepPattern(2);
  }
  else
  {
    statusMessage = "Normal";
    digitalWrite(RED_LED, LOW);
    digitalWrite(GREEN_LED, HIGH);
  }

  // Send to Blynk ONLY when WiFi connected
  if (WiFi.status() == WL_CONNECTED)
  {
    Blynk.virtualWrite(V1, digitalRead(RED_LED));
    Blynk.virtualWrite(V2, digitalRead(GREEN_LED));
    Blynk.virtualWrite(V3, gas1);
    Blynk.virtualWrite(V4, gas2);
    Blynk.virtualWrite(V5, flame1);
    Blynk.virtualWrite(V6, flame2);
    Blynk.virtualWrite(V7, statusMessage);
  }

  // Serial Debug
  Serial.print("Gas1: "); Serial.print(gas1);
  Serial.print(" | Gas2: "); Serial.print(gas2);
  Serial.print(" | Flame1: "); Serial.print(flame1);
  Serial.print(" | Flame2: "); Serial.print(flame2);
  Serial.print(" | Status: "); Serial.println(statusMessage);

  delay(500);
}

void beepPattern(int count)
{
  for (int i = 0; i < count; i++)
  {
    tone(BUZZER_PIN, 2000);
    delay(200);
    noTone(BUZZER_PIN);
    delay(200);
  }
}
