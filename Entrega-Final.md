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


