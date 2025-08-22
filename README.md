# NODEMCU_BLYNK_YAZI_VE_LED


#define BLYNK_TEMPLATE_ID "TMPL6wrmkY8nM"
#define BLYNK_TEMPLATE_NAME "LED1"
#define BLYNK_AUTH_TOKEN "sRLpaeXnlpmDWbK2O3sOYbGqzfEdCt0L"
#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>

#include <BlynkSimpleEsp8266.h>
#include <WidgetTerminal.h>

WidgetTerminal terminal(V2); // Blynk uygulamasında Terminal widget'ı V2'ye bağlı olmalı

char auth[] = "sRLpaeXnlpmDWbK2O3sOYbGqzfEdCt0L";
char ssid[] = "KENDİNE GÖRE DOLDUR";
char pass[] = "KENDİNE GÖRE DOLDUR";

#define LED_PIN D0

// PWM ile LED parlaklığı için
BLYNK_WRITE(V3) // Slider widget'ı V3 pinine bağlı olmalı
{
  int pwmValue = param.asInt(); // 0-1023 arası değer
  analogWrite(LED_PIN, pwmValue);
  Serial.print("LED PWM değeri: ");
  Serial.println(pwmValue);
}

void setup()
{
  Serial.begin(115200);
  Blynk.begin(auth, ssid, pass);
  pinMode(LED_PIN, OUTPUT);

  terminal.println("NodeMCU hazır!");
  terminal.println("Buraya yazdığınız mesajlar NodeMCU'da görünecek.");
  terminal.flush();
}

void loop()
{
  Blynk.run();
}

BLYNK_WRITE(V1) // Butonun “Virtual Pin”i V1 ise
{
  int ledState = param.asInt();
  Serial.print("BLYNK_WRITE(V1) çağrıldı, ledState: ");
  Serial.println(ledState);
  digitalWrite(LED_PIN, ledState);
}

BLYNK_WRITE(V2) // Terminal widget'tan gelen mesajı yakala
{
  String mesaj = param.asStr();
  terminal.println("Gelen mesaj: " + mesaj);
  terminal.flush();
  Serial.println("Blynk Terminal'den mesaj alındı: " + mesaj);
}
