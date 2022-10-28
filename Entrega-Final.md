# Entrega Final
Para la entrega final se realizó una conexión del ESP32 con Firebase
## Software ESP32

Para ello, primero se configuró el ESP32 para realizar la conexión al Wi-Fi utilizando la
Api Key obtenia en firebase, asi como el database url

``` C
/*Configuracion esp32*/
#include <esp_wpa2.h>
#include <Arduino.h>
#if defined(ESP32)
  #include <WiFi.h>
#elif defined(ESP8266)
  #include <ESP8266WiFi.h>
#endif
#include <Firebase_ESP_Client.h>

//Credenciales
#include "password.h"

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Insert your network credentials
const char* ssid = "Tec"; 
#define EAP_IDENTITY AUTH
#define EAP_PASSWORD PASSWORD

// Insert Firebase project API Key
#define API_KEY "apiKey"

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "database_url" 


```

De esta manera se realizaron las configuraciones necesarias para cada sensor, 
inicializándolos en un método propio:

1.- Sensor PIR
``` C
void pir_setup(){
  pinStatePrevious = pinStateCurrent; // store old state
  pinStateCurrent = digitalRead(PIN_TO_SENSOR);   // read new state

  if (pinStatePrevious == LOW && pinStateCurrent == HIGH) 
  {   // pin state change: LOW -> HIGH
    Serial.println("Motion detected!");
    pirValue = 1;
    // TODO: turn on alarm, light or activate a device ... here
  }
  else if (pinStatePrevious == HIGH && pinStateCurrent == LOW) 
  {   // pin state change: HIGH -> LOW
    
    Serial.println("Motion stopped!");
    pirValue = 0;
    // TODO: turn off alarm, light or deactivate a device ... here
  }
  
  }

```







