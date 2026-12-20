
#include <WiFi.h>
#include <ThingSpeak.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <DHT.h>

// ================= WIFI SETTINGS =================

const char* WIFI_SSID = "ashok";
const char* WIFI_PASSWORD = "Ashok@07";

// ================= THINGSPEAK SETTINGS =================

unsigned long CHANNEL_ID = 3613756;
const char* WRITE_API_KEY = "Y5T6K0VJJARNMLHB";

WiFiClient client;

// ================= OLED SETTINGS =================

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_ADDR 0x3C

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

// ================= PIN DEFINITIONS =================

#define DHTPIN 4
#define DHTTYPE DHT11

#define TRIG_PIN 5
#define ECHO_PIN 18
#define IR_PIN 19

#define LIGHT_LED_PIN 25
#define ALERT_LED_PIN 26

#define SMOKE_PIN 34
#define LDR_PIN 35

DHT dht(DHTPIN, DHTTYPE);

// ================= THRESHOLDS =================

const int SMOKE_THRESHOLD = 1600;
const int DIST_THRESHOLD = 25;

const float TEMP_THRESHOLD = 32.0;
const float HUM_THRESHOLD = 80.0;

const int LDR_THRESHOLD = 2000;

// ================= DISPLAY CONTROL =================

int currentCase = 0;
const int TOTAL_CASES = 6;

unsigned long lastSwitchTime = 0;
const unsigned long CASE_DURATION = 2000;

// ================= THINGSPEAK TIMER =================

unsigned long lastUploadTime = 0;
const unsigned long UPLOAD_INTERVAL = 15000;

// ================= SENSOR VALUES =================

int smokeVal = 0;
int ldrVal = 0;

float distance = 0;
float temp = 0;
float hum = 0;

bool irDetected = false;
bool darkDetected = false;
bool alert = false;

// ================= PRINT FUNCTION =================

void printBoth(const String &text) {
  display.println(text);
  Serial.println(text);
}

// ================= WIFI CONNECTION =================

void connectWiFi() {

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  Serial.print("Connecting to WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi Connected!");

  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());

  ThingSpeak.begin(client);
}

// ================= READ ALL SENSORS =================

void readSensors() {

  smokeVal = analogRead(SMOKE_PIN);
  ldrVal = analogRead(LDR_PIN);

  irDetected = (digitalRead(IR_PIN) == LOW);

  darkDetected = (ldrVal > LDR_THRESHOLD);

  // Ultrasonic sensor

  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);

  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) {
    distance = 0;
  } else {
    distance = duration * 0.0343 / 2.0;
  }

  // DHT11 sensor

  temp = dht.readTemperature();
  hum = dht.readHumidity();

  // Automatic night light
s
  digitalWrite(LIGHT_LED_PIN, darkDetected ? HIGH : LOW);

  // Alert calculation

  bool dhtError = isnan(temp) || isnan(hum);

  alert = false;

  if (smokeVal > SMOKE_THRESHOLD ||
      (distance > 0 && distance < DIST_THRESHOLD) ||
      irDetected ||
      (!dhtError &&
       (temp > TEMP_THRESHOLD || hum > HUM_THRESHOLD))) {

    alert = true;
  }
}

// ================= UPLOAD TO THINGSPEAK =================

void uploadToThingSpeak() {

  readSensors();

  bool dhtError = isnan(temp) || isnan(hum);

  ThingSpeak.setField(1, smokeVal);
  ThingSpeak.setField(2, distance);
  ThingSpeak.setField(5, irDetected ? 1 : 0);
  ThingSpeak.setField(6, ldrVal);
  ThingSpeak.setField(7, darkDetected ? 1 : 0);
  ThingSpeak.setField(8, alert ? 1 : 0);

  if (!dhtError) {
    ThingSpeak.setField(3, temp);
    ThingSpeak.setField(4, hum);
  }

  int response = ThingSpeak.writeFields(
    CHANNEL_ID,
    WRITE_API_KEY
  );

  if (response == 200) {

    Serial.println("ThingSpeak Upload Successful!");

  } else {

    Serial.print("ThingSpeak Upload Failed: ");
    Serial.println(response);
  }

  Serial.println("------ CLOUD DATA ------");

  Serial.print("Smoke: ");
  Serial.println(smokeVal);

  Serial.print("Distance: ");
  Serial.println(distance);

  Serial.print("Temperature: ");
  Serial.println(temp);

  Serial.print("Humidity: ");
  Serial.println(hum);

  Serial.print("IR: ");
  Serial.println(irDetected);

  Serial.print("LDR: ");
  Serial.println(ldrVal);

  Serial.print("Night Light: ");
  Serial.println(darkDetected);

  Serial.print("Alert: ");
  Serial.println(alert);
}

// ================= SETUP =================

void setup() {

  Serial.begin(115200);

  delay(500);

  dht.begin();

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  pinMode(IR_PIN, INPUT);

  pinMode(LIGHT_LED_PIN, OUTPUT);
  pinMode(ALERT_LED_PIN, OUTPUT);

  Wire.begin(21, 22);

  // OLED initialization

  if (!display.begin(SSD1306_SWITCHCAPVCC, OLED_ADDR)) {

    Serial.println("OLED not found!");

  } else {

    display.clearDisplay();
    display.setTextColor(WHITE);
    display.setTextSize(1);
    display.setCursor(10, 25);

    printBoth("SYSTEM STARTING...");

    display.display();

    delay(1500);
  }

  // WiFi connection

  connectWiFi();

  lastSwitchTime = millis();
  lastUploadTime = millis();
}

// ================= MAIN LOOP =================

void loop() {

  // Switch OLED screen every 2 seconds

  if (millis() - lastSwitchTime >= CASE_DURATION) {

    lastSwitchTime = millis();

    currentCase++;

    if (currentCase >= TOTAL_CASES) {
      currentCase = 0;
    }
  }

  // Upload to ThingSpeak every 15 seconds

  if (millis() - lastUploadTime >= UPLOAD_INTERVAL) {

    lastUploadTime = millis();

    if (WiFi.status() == WL_CONNECTED) {

      uploadToThingSpeak();

    } else {

      Serial.println("WiFi Disconnected!");
      WiFi.reconnect();
    }
  }

  // Read LDR continuously

  ldrVal = analogRead(LDR_PIN);

  darkDetected = (ldrVal > LDR_THRESHOLD);

  digitalWrite(LIGHT_LED_PIN, darkDetected ? HIGH : LOW);

  // OLED display

  display.clearDisplay();

  Serial.println("=========================");

  switch (currentCase) {

    // CASE 1: SMOKE SENSOR

    case 0: {

      int value = analogRead(SMOKE_PIN);

      bool detected = value > SMOKE_THRESHOLD;

      digitalWrite(ALERT_LED_PIN, detected ? HIGH : LOW);

      display.setTextSize(1);
      display.setCursor(0, 0);

      printBoth("[1/6] SMOKE SENSOR");

      if (detected) {

        display.setTextSize(2);
        display.setCursor(0, 16);
        printBoth("SMOKE");

        display.setCursor(0, 34);
        printBoth("DETECTED!");

        display.setTextSize(1);
        display.setCursor(0, 54);

        printBoth("Level: " + String(value));

      } else {

        display.setCursor(0, 22);
        printBoth("Status: NORMAL");

        display.setCursor(0, 40);
        printBoth("Smoke: " + String(value));
      }

      break;
    }

    // CASE 2: ULTRASONIC SENSOR

    case 1: {

      digitalWrite(TRIG_PIN, LOW);
      delayMicroseconds(2);

      digitalWrite(TRIG_PIN, HIGH);
      delayMicroseconds(10);

      digitalWrite(TRIG_PIN, LOW);

      long duration = pulseIn(ECHO_PIN, HIGH, 30000);

      int dist = duration * 0.034 / 2;

      bool detected = (dist > 0 && dist < DIST_THRESHOLD);

      digitalWrite(ALERT_LED_PIN, detected ? HIGH : LOW);

      display.setTextSize(1);
      display.setCursor(0, 0);

      printBoth("[2/6] ULTRASONIC");

      if (detected) {

        display.setTextSize(2);
        display.setCursor(0, 16);
        printBoth("OBJECT");

        display.setCursor(0, 34);
        printBoth("DETECTED!");

        display.setTextSize(1);
        display.setCursor(0, 54);

        printBoth("Dist: " + String(dist) + " cm");

      } else {

        display.setCursor(0, 22);
        printBoth("Status: AREA CLEAR");

        display.setCursor(0, 40);
        printBoth("Distance: " + String(dist) + " cm");
      }

      break;
    }

    // CASE 3: DHT11 SENSOR

    case 2: {

      float t = dht.readTemperature();
      float h = dht.readHumidity();

      bool error = isnan(t) || isnan(h);

      bool highTemp = (!error && t > TEMP_THRESHOLD);
      bool highHum = (!error && h > HUM_THRESHOLD);

      digitalWrite(ALERT_LED_PIN,
                   (highTemp || highHum) ? HIGH : LOW);

      display.setTextSize(1);
      display.setCursor(0, 0);

      printBoth("[3/6] DHT11 SENSOR");

      if (error) {

        display.setCursor(0, 25);
        printBoth("DHT11 READ ERROR!");

      } else if (highTemp || highHum) {

        display.setTextSize(2);
        display.setCursor(0, 16);

        printBoth(highTemp ? "HIGH TEMP" : "HIGH HUM");

        display.setCursor(0, 34);
        printBoth("DETECTED!");

        display.setTextSize(1);
        display.setCursor(0, 54);

        printBoth("T:" + String(t, 1) +
                  "C H:" + String(h, 0) + "%");

      } else {

        display.setCursor(0, 20);
        printBoth("Status: NORMAL");

        display.setCursor(0, 36);
        printBoth("Temp: " + String(t, 1) + " C");

        display.setCursor(0, 50);
        printBoth("Hum: " + String(h, 0) + " %");
      }

      break;
    }

    // CASE 4: IR SENSOR

    case 3: {

      bool detected = (digitalRead(IR_PIN) == LOW);

      digitalWrite(ALERT_LED_PIN, detected ? HIGH : LOW);

      display.setTextSize(1);
      display.setCursor(0, 0);

      printBoth("[4/6] IR SENSOR");

      if (detected) {

        display.setTextSize(2);
        display.setCursor(0, 22);
        printBoth("IR");

        display.setCursor(0, 40);
        printBoth("DETECTED!");

      } else {

        display.setCursor(0, 28);
        printBoth("Status: NO OBSTACLE");
      }

      break;
    }

    // CASE 5: LDR SENSOR

    case 4: {

      digitalWrite(ALERT_LED_PIN, LOW);

      display.setTextSize(1);
      display.setCursor(0, 0);

      printBoth("[5/6] LDR SENSOR");

      if (darkDetected) {

        display.setTextSize(2);
        display.setCursor(0, 16);

        printBoth("DARKNESS");

        display.setCursor(0, 34);
        printBoth("DETECTED!");

        display.setTextSize(1);
        display.setCursor(0, 54);

        printBoth("Night LED: ON");

      } else {

        display.setCursor(0, 22);
        printBoth("Status: BRIGHT");

        display.setCursor(0, 40);
        printBoth("Night LED: OFF");
      }

      break;
    }

    // CASE 6: CLOSING MESSAGE

    case 5: {

      digitalWrite(ALERT_LED_PIN, LOW);

      display.setTextSize(2);
      display.setCursor(18, 14);

      printBoth("varata");

      display.setCursor(10, 38);

      printBoth("mameyyyy");

      break;
    }
  }

  display.display();

  delay(250);
}
