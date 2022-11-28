
INSTITUTO TECNOLÓGICO Y DE ESTUDIOS SUPERIORES DE MONTERREY


Campus Puebla


Reporte de elaboración - alcoholimetro digital


TC1004B - Implementación del internet de las cosas

Integrante:

[Eleazar Olivas Gaspar](mailto:a01731405@tec.mx) | A01731405

[Ulises Hernández Hernández](mailto:a01735823@tec.mx) | A01735823

Profesores:

Emmanuel Rios Torres

Alba Adriana Romero Garcia

Noviembre 2022


#Reporte 
Para empezar con el proyecto empezamos por el conectar nuestros elementos con el ESP32 con el fin de tener listo las conecciones del prototipo.
Lo siguiente se puede observar con ayuda del siguiente diagrama.

![Screenshot (136)](https://user-images.githubusercontent.com/50670632/204344666-b0e934d3-2db7-4dcd-8f4b-b9d41406fd68.png)

Figura1: Diagrama de conneciones de prototipado realizado en: [circuitos.io](<https//:circuito.io/app>).

![WhatsApp Image 2022-11-28 at 12 50 40](https://user-images.githubusercontent.com/50670632/204357678-7d9576f4-5d91-4f89-8f53-b7bab518b559.jpeg)

Figura2: Imagen de el cableado final en el protoboard.

![WhatsApp Image 2022-11-28 at 12 50 48](https://user-images.githubusercontent.com/50670632/204357968-be724f53-5f98-4a8d-bce1-2a3efdf285d4.jpeg)

Figura3: Imagen del protoboard conectado con el Esp32.

Para lograr estas conneciones es importante el ayudarse de recursos conocidos como pinouts, en los cuales se especifica la manera en la cuales se podria llegar a conectar.

![Screenshot (142)](https://user-images.githubusercontent.com/50670632/204377735-d41372a6-1c96-4fdd-b359-c6143228ae60.png)

Figura4: Muestra pinout de Esp32

De la misma manera se debe de tener a consideración los pinouts de los demás elementos.

![image_2022-11-28_145043675](https://user-images.githubusercontent.com/50670632/204378162-5848d3db-56b0-45d9-be08-efa3bcd4af7a.png)

Figura5: ARD365 pinout

![image](https://user-images.githubusercontent.com/50670632/204378241-8455692c-bb87-40e8-aae1-4cbcd23b1280.png)

Figura6: Mq-3 pinout

![image_2022-11-28_145219587](https://user-images.githubusercontent.com/50670632/204378442-d471d8e1-563c-4b2d-804c-cece4a51cd95.png)

Figura7: Mq-135 pinout

![image](https://user-images.githubusercontent.com/50670632/204378978-4282df76-a32a-4239-b721-b98bd0cf3d61.png)

Figura8: DHT-11 pinout

Con las conecciónes apropiadas se procede a conectar la base de datos con appinventor para mandar el numero al display de 7 segmentos.

![image](https://user-images.githubusercontent.com/50670632/204379402-66a26fd3-16e4-4545-b43d-18dafb0fce9c.png)

Figura9: Coneción de appinventor con la base de datos.

![image](https://user-images.githubusercontent.com/50670632/204384201-dee93511-0f43-4cfd-9b28-ffc5530f426d.png)

Figura10: bloques para el funcionamiento de appinventor

![image](https://user-images.githubusercontent.com/50670632/204379566-7dd79afe-147c-48c9-a8ba-8cabe7116d1c.png)

Figura11: Base de datos con actualización de datos por medio de app inventor.

![image_2022-11-28_125923460](https://user-images.githubusercontent.com/50670632/204358795-98c0ec0a-1507-4bcf-988d-4c71b5b51235.png)

Figura12:Imagen de la inicialización de proyecto en firebase.

![image_2022-11-28_130526483](https://user-images.githubusercontent.com/50670632/204359922-85e3c587-9c90-41f6-b0c9-1e45a87d0b46.png)

Figura13:Imagen de la base de datos configuada para recibir la información de sensores.

Con estos dos requisitos completados procedimos a empezar el desarrollo del código para la la implementacion de los sensores en la base de datos y
el funcionamiento en conjunto con app inventor. El cual se puede encontrar en el repositorio.

![image_2022-11-28_131634795](https://user-images.githubusercontent.com/50670632/204362042-d8e71548-c5b3-477d-89da-6f8886dceded.png)

Figura14: Primeros datos recibidos en la base de datos.

lo anterior es posible por medio del código dentro del esp32.

´´´/*
 *  This example shows how to use WPA2 enterprise
 *  Written by: Jeroen Beemster
 *  12 July 2017
 *  Version 1.00
 */

#include <esp_wpa2.h>
#include <WiFi.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include "Arduino.h"
#include "addons/RTDBHelper.h"

#include "DHT.h"
#define DHTPIN 32
#define DHTTYPE DHT11   // DHT 11

const char* ssid = "Tec";
#define EAP_IDENTITY "a01735823@tec.mx"
#define EAP_PASSWORD "#Lunabb2020"

// Firebase insert auth
#define USER_EMAIL "a01735823@tec.mx"
#define USER_PASSWORD "#Lunabb2020"




// Insert Firebase project API Key
#define API_KEY "AIzaSyBtUBcMDPVuSdsSVTUT_XRoV7RbxSEXRWE"//AIzaSyCush_8W74MW4SfN3NgmAFBr7GGDfwnjkA

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://esp32-firebase-iot-dc703-default-rtdb.firebaseio.com/"

//Define Firebase Data object
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;

unsigned long sendDataPrevMillis = 0;
int intValue;
float floatValue;

bool signupOK = false;
int count = 0;
DHT dht(DHTPIN, DHTTYPE);


/*
 *  everyhting below this, in loop(), is just a standard request to a webserver and nothing else than an example to show that is works.
 *
 */

int value = 0;
const int freq = 5000;
const int ledChannel = 0;
const int resolution = 8;


//se demuestra el manejo del display de siete segmentos

//se declaran los pines a usar
//int LEDs[] = {8,9,7,6,4,3,2};        // for Arduino microcontroller
//int LEDs[] = {D2,D1,D3,D4,D6,D7,D8}; // for ESP8266 microcontroller
int LEDs[] = {22,23,21,19,18,17,16};    // for ESP32 microcontroller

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
int ten[] = {1, 0, 0, 0, 0, 0, 0};   // diez, A


//se declara contador
unsigned char contador = 0;
int intValue2 = 0; 
String sValue = "";

//función que despliega del 0 al F
/*void segment_display(int valor)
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
        default:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], ten[i]);
                    break;          
    }
}
*/

void setup() {
    //for (int i = 0; i<7; i++) pinMode(LEDs[i], OUTPUT);
    Serial.begin(115200);
    delay(10);
    Serial.println(F("DHTxx test!"));

    dht.begin();

    Serial.println();
    Serial.print("Connecting to ");
    Serial.println(ssid);

    // WPA2 enterprise magic starts here
    WiFi.disconnect(true);
    WiFi.mode(WIFI_STA);   //init wifi mode
  //esp_wifi_set_mac(ESP_IF_WIFI_STA, &masterCustomMac[0]);
  Serial.print("MAC >> ");
  Serial.println(WiFi.macAddress());
  Serial.printf("Connecting to WiFi: %s ", ssid);
  //esp_wifi_sta_wpa2_ent_set_ca_cert((uint8_t *)incommon_ca, strlen(incommon_ca) + 1);
  esp_wifi_sta_wpa2_ent_set_identity((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
  esp_wifi_sta_wpa2_ent_set_username((uint8_t *)EAP_IDENTITY, strlen(EAP_IDENTITY));
  esp_wifi_sta_wpa2_ent_set_password((uint8_t *)EAP_PASSWORD, strlen(EAP_PASSWORD));
  //esp_wpa2_config_t configW = WPA2_CONFIG_INIT_DEFAULT();
  //esp_wifi_sta_wpa2_ent_enable(&configW);
  esp_wifi_sta_wpa2_ent_enable();
    // WPA2 enterprise magic ends here


    WiFi.begin(ssid);

    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }

    Serial.println("");
    Serial.println("WiFi connected");
    Serial.println("IP address: ");
    Serial.println(WiFi.localIP());

///* Assign the api key (required) */
  config.api_key = API_KEY;

  /* Assign the RTDB URL (required) */
  config.database_url = DATABASE_URL;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
}





void loop() {
  float h = dht.readHumidity();
  // Read temperature as Celsius (the default)
  float t = dht.readTemperature();
  // Read temperature as Fahrenheit (isFahrenheit = true)
  float f = dht.readTemperature(true);

  // Compute heat index in Fahrenheit (the default)
  //float hif = dht.computeHeatIndex(f, h);
  // Compute heat index in Celsius (isFahreheit = false)
  float hic = dht.computeHeatIndex(t, h, false);

  int calidad = analogRead(33);
  int alco = analogRead(4);
  int agua = analogRead(26);

  
    if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis > 8000 || sendDataPrevMillis == 0)) {
    sendDataPrevMillis = millis();
    /*
    if (Firebase.RTDB.getInt(&fbdo, "/test/int")) {
      if (fbdo.dataType() == "int") {
        intValue = fbdo.intData();
        segment_display(intValue);
        Serial.println(intValue);
      }
    }*/
    if (Firebase.RTDB.getString(&fbdo, "/test/int")){
      if (fbdo.dataType() == "string"){
        sValue = fbdo.stringData(); 
      }
    int value = sValue.toInt();
    switch(value)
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
        default:
                    for (int i = 0; i<7; i++) digitalWrite(LEDs[i], ten[i]);
                    break;          
       }
     }

    /*
    if (Firebase.RTDB.getInt(&fbdo, "/test/int1")) {
      if (fbdo.dataType() == "int") {
        intValue2 = fbdo.intData();
        //ledcWrite(ledChannel, intValue2);
        //delay(15);
        //pmw(intValue2);
        Serial.println(intValue2);
      }
    }
    else {
      Serial.println(fbdo.errorReason());
    }*/

   // Write an Int number on the database path test/int
    if (Firebase.RTDB.setFloat(&fbdo, "test/Humedad", h)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    //count++;

    // Write an Float number on the database path test/float
    if (Firebase.RTDB.setFloat(&fbdo, "test/Temperatura",hic )){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    /*
    //////////////
    if (Firebase.RTDB.setFloat(&fbdo, "test/float", hif)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
    */
    if (Firebase.RTDB.setInt(&fbdo, "test/CalidadAire",calidad)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }


    if (Firebase.RTDB.setInt(&fbdo, "test/Alcohol",alco)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }


    if (Firebase.RTDB.setInt(&fbdo, "test/Agua",agua)){
      Serial.println("PASSED");
      Serial.println("PATH: " + fbdo.dataPath());
      Serial.println("TYPE: " + fbdo.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + fbdo.errorReason());
    }
  }
  for (int i = 0; i<7; i++) pinMode(LEDs[i], OUTPUT);
}´´´
