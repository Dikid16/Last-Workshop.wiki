# Workshop #6
En el siguiente reporte se documentará la realización del Workshop #6, en donde se explicarán generalidades de la solución propuesta.
## Diagrama de Actividades
![Diagrama de Actividad drawio](https://github.com/Dikid16/Last-Workshop/assets/102059573/c2979eb3-bd03-42c6-a739-fbe3cccadf66)
## Documentación del código
A continuación se documentará el código realizado en Arduino IDE por medio de comentarios dentro del código que explicará brevemente su funcionamiento dentro del código:

Principalmente el primer código realiza la conexión del ESP32 con ThingSpeak
#include <Arduino.h>
#include <Wire.h>
#include "WiFi.h"
#include "ThingSpeak.h"

#define CHANNEL_ID 2530435
#define CHANNEL_API_KEY "WGXZW10NC023EZFI"

WiFiClient cliente; // Objeto cliente para la conexión WiFi

int counter = 0; // Contador para enviar datos a ThingSpeak

#define WIFI_TIMEOUT_MS 20000 // Tiempo máximo de espera para la conexión WiFi
#define WIFI_NETWORK "Diego Andrés's Galaxy S23 Ultra" // Nombre de tu red WiFi
#define WIFI_PASSWORD "elbichosiu" // Contraseña de tu red WiFi

void connectToWiFi(){
  Serial.print("Conectando");
  WiFi.mode(WIFI_STA); // Configura el modo de WiFi como estación
  WiFi.begin(WIFI_NETWORK, WIFI_PASSWORD); // Conecta a la red WiFi especificada

  unsigned long startAttemptTime = millis(); // Tiempo de inicio de intento de conexión
  while (WiFi.status() != WL_CONNECTED && millis() - startAttemptTime < WIFI_TIMEOUT_MS){
    Serial.print("."); // Muestra puntos mientras intenta conectarse
    delay(100);
  }

  if(WiFi.status() != WL_CONNECTED){
    Serial.println("Failed"); // Muestra "Failed" si la conexión WiFi falla
  }else{
    Serial.print("Conectado"); // Muestra "Conectado" si se conecta correctamente
    Serial.println(WiFi.localIP()); // Muestra la dirección IP asignada al ESP32
  }
}

void setup() {
  Serial.begin(9600);  // Inicia la comunicación serial a 9600 baudios
  connectToWiFi(); // Llama a la función para conectarse a la red WiFi
  ThingSpeak.begin(cliente); // Inicia la comunicación con ThingSpeak
}

void loop() {
  Wire.requestFrom(8, 2);    // Solicita 2 bytes del dispositivo periférico #8

  while (Wire.available()) { // Mientras haya datos disponibles en el bus I2C
    int c = Wire.read(); // Lee un byte del bus I2C
    Serial.print(c); // Imprime el byte leído por el bus I2C
  }

  delay(500); // Espera medio segundo
  counter++; // Incrementa el contador
  ThingSpeak.writeField(CHANNEL_ID, 1, counter, CHANNEL_API_KEY); // Envía el contador a ThingSpeak
  delay(2000); // Espera 2 segundos antes de la siguiente iteración
}

El segundo código el maestro realiza la petición y el esclavo cuando la recibe, devuelve el dato
#include <Wire.h> // Incluye la librería Wire para la comunicación I2C

void setup() {
  Serial.begin(9600); // Inicia la comunicación serial a 9600 baudios
  Wire.begin(8);      // Inicia la comunicación I2C con la dirección #8
  Wire.onRequest(requestEvent); // Registra la función requestEvent como evento de solicitud
}

void loop() {
  delay(100); // Espera 100 milisegundos
}

// Función que se ejecuta cuando el maestro solicita datos
void requestEvent() {
  int value = analogRead(A0); // Lee el valor del pin A0 (0-1023)
  float volts = (value * 5) / 1023.0; // Convierte el valor a voltaje (0-5V)
  int celsius = volts * 100; // Convierte el voltaje a temperatura en grados Celsius

  Wire.write(celsius); // Envía el valor de temperatura (en bytes) al maestro a través de I2C
}



## Testing
![Imagen de WhatsApp 2024-05-03 a las 22 50 49_552abd9b](https://github.com/Dikid16/Last-Workshop/assets/65243655/3830ec00-c03e-4d40-9976-33894b539b91)

## Link de Youtube
https://youtu.be/S-_peVONohw?si=Fcxo1GOGIuXRQ6I3 