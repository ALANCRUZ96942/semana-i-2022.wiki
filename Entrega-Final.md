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
2.- Sensor dht11
``` C
void dht11_setup(){
        // Wait a few seconds between measurements.
    
      // Reading temperature or humidity takes about 250 milliseconds!
      // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
       h = dht.readHumidity();
      // Read temperature as Celsius (the default)
       temp = (int)dht.readTemperature();
      // Read temperature as Fahrenheit (isFahrenheit = true)
       f = dht.readTemperature(true);
    
      // Check if any reads failed and exit early (to try again).
      if (isnan(h) || isnan(t) || isnan(f)) 
      {
        Serial.println(F("Failed to read from DHT sensor!"));
        return;
      }
    
      // Compute heat index in Fahrenheit (the default)
       hif = dht.computeHeatIndex(f, h);
      // Compute heat index in Celsius (isFahreheit = false)
       hic = dht.computeHeatIndex(t, h, false);
  }

```
3.- Sensor Ultrasónico (HC-SR04)


``` C
void ultras_setup(){
      // Clears the trigPin
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    // Sets the trigPin on HIGH state for 10 micro seconds
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
  
    // Reads the echoPin, returns the sound wave travel time in microseconds
    duration = pulseIn(echoPin, HIGH);
  
    // Calculate the distance
    distanceCm = duration * SOUND_SPEED/2;
  
    // Convert to inches
    distanceInch = distanceCm * CM_TO_INCH;

}
```
De igual manera la función para escribir números en el display de 7 segmentos:

``` C

/*Display de 7 segmentos*/
//se demuestra el manejo del display de siete segmentos
//se declaran los pines a usar
//int LEDs[] = {8,9,7,6,4,3,2};        // for Arduino microcontroller
//int LEDs[] = {D2,D1,D3,D4,D6,D7,D8}; // for ESP8266 microcontroller
int LEDs[] = {22,23,21,19,17,2,15};    // for ESP32 microcontroller
//se declaran los arreglos que forman los dígitos
int zero[] = {0, 1, 1, 1, 1, 1, 1};   // cero
int one[] = {0, 0, 0, 0, 1, 1, 0};   // uno
int two[] = {1, 0, 1, 1, 0, 1, 1};   // dos
int three[] = {1, 0, 0, 1, 1, 1, 1};   // tres
int four[] = {1, 1, 0, 0, 1, 1, 0};   // cuatro 
int five[] = {1, 1, 0, 1, 1, 0, 1};   // cinco
int six[] = {1, 1, 1, 1, 1, 0, 1};   // seis
int seven[] = {1, 0, 0, 0, 1, 1, 1};   // siete
int eight[] = {1, 1, 1, 1, 1, 1, 1}; // ocho
int nine[] = {1, 1, 0, 1, 1, 1, 1};   // nueve
int ten[] = {1, 1, 1, 0, 1, 1, 1};   // diez, A
int eleven[] = {1, 1, 1, 1, 1, 0, 0};   // once, b
int twelve[] = {0, 1, 1, 1, 0, 0, 1};   // doce, C
int thirteen[] = {1, 0, 1, 1, 1, 1, 0};   // trece, d
int fourteen[] = {1, 1, 1, 1, 0, 0, 1};   // catorce, E
int fifteen[] = {1, 1, 1, 0, 0, 0, 1};   // quince, F
//se declara contador
unsigned char contador = 0;
//función que despliega del 0 al F
void segment_display(unsigned char valor)
{
    switch(valor)
    {
        case 0:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], zero[i]);
                    break;
        case 1:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], one[i]);
                    break;
        case 2:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], two[i]);
                    break;
        case 3:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], three[i]);
                    break;
        case 4:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], four[i]);
                    break;
        case 5:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], five[i]);
                    break;
        case 6:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], six[i]);
                    break;
        case 7:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], seven[i]);
                    break;
        case 8:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], eight[i]);
                    break;
        case 9:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], nine[i]);
                    break;
        case 10:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], ten[i]);
                    break;
        case 11:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], eleven[i]);
                    break;
        case 12:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], twelve[i]);
                    break;
        case 13:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], thirteen[i]);
                    break;
        case 14:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], fourteen[i]);
                    break;
        case 15:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], fifteen[i]);
                    break; 
        default:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], zero[i]);
                    break;          
    }
}


```


En el Void Loop se reciben y envían y reciben los datos de FireBase

``` C
void loop() {
    ultras_setup();
    dht11_setup();
    pir_setup();
    // Prints the distance in the Serial Monitor


     if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
    {
        sendDataPrevMillis = millis();
        
        // temperature
        if (Firebase.RTDB.setInt(&fbdo, "test/temp", temp))
        {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        }
        else 
        {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }


        // humidity
        if (Firebase.RTDB.setInt(&fbdo, "ejemplo/humidity", h))
        {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        }
        else 
        {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }
        
        //count++;
    
        // Write an Float number on the database path test/float
        if (Firebase.RTDB.setFloat(&fbdo, "ejemplo/distance", distanceCm))
        {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        }
        else 
        {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }
                // Write an Float number on the database path test/float
        if (Firebase.RTDB.setFloat(&fbdo, "ejemplo/move", pirValue))
        {
            Serial.println("PASSED");
            Serial.println("PATH: " + fbdo.dataPath());
            Serial.println("TYPE: " + fbdo.dataType());
        }
        else 
        {
            Serial.println("FAILED");
            Serial.println("REASON: " + fbdo.errorReason());
        }


        //lee primer dato
       if (Firebase.RTDB.getString(&fbdo, "/ejemplo/digito")) 
        //if (Firebase.RTDB.getInt(&fbdo, "/test/digito")) 
        {
             if (fbdo.dataType() == "string")
            //if (fbdo.dataType() == "int") 
            {
                sValue = fbdo.stringData();
                //intValue = fbdo.intData();
                intValue = sValue.toInt();
                segment_display(intValue);
                Serial.println(intValue);
            }
        }
        else 
        {
            Serial.println(fbdo.errorReason());
        }
        //lee segundo dato
        //if (Firebase.RTDB.getInt(&fbdo, "/ejemplo/pwm")) 
        if (Firebase.RTDB.getString(&fbdo, "/ejemplo/pwm")) 
        {
           if (fbdo.dataType() == "string") 
            //if (fbdo.dataType() == "int") 
            {
                //pwmValue = fbdo.intData();
                pValue = fbdo.stringData();
                pwmValue = pValue.toInt();
                ledcWrite(ledChannel,pwmValue); 
                Serial.println(pwmValue);
            }
        }
        else 
        {
            Serial.println(fbdo.errorReason());
        }
    }

}


```

## Conexiones de Hardware

Las conexiones del ESP32 a los sensores y actuadores (LED y Display) son las siguientes:

![](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/conexiones.png)




Imagen de prototipo físico:

![Prototipo](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/prototipo.jpeg)

Video de funcionamiento:
[![Video](https://img.youtube.com/vi/eBISrXU2X84/0.jpg)](https://www.youtube.com/watch?v=eBISrXU2X84)

Finalmente de igual manera se realizó una aplicación en AppInventor para el envío y recepción de los datos:


![](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/screenshot.jpeg| width=100)

Funcionando de la siguiente manera:

### Bloques para la recepción de datos
![](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/recepcion.png)


### Bloques para el envío de datos
![](https://github.com/ALANCRUZ96942/semana-i-2022/blob/main/assets/envio.png)


