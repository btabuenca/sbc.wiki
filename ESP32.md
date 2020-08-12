# ESP8266, Sparkfun ESP32 Thing, Espressif ESP32
## Librerías
* Adafruit_VEML7700.h -> Librería que facilita el uso del **sensor VEML7700**. Nos da flexibilidad a la hora de configurarlo, pues define macros y constantes muy útiles. Se busca por el nombre Adafruit VEML7700 Library. [[adafruit]](https://github.com/adafruit/Adafruit_VEML7700)
* arduino-sht: librería externa adaptada para el sensor SHT85 utilizado en el sistema para leer la **humedad y temperatura relativas**.
* ArduinoOTA.h -> Aporta la funcionalidad de Over-The-Air Programming (**OTA**). Viene instalado con el IDE de Arduino. [[ArduinoOTA for 8266]](https://github.com/esp8266/Arduino/blob/master/libraries/ArduinoOTA/ArduinoOTA.h)
* ESP8266mDNS.h -> Viene instalado al añadir al IDE de Arduino el soporte para la placa NodeMCU.
* ESP8266WiFi.h -> Se utiliza, junto con ESP8266mDNS y WiFiUdp para permitir la conexión a internet a través de **WiFi**. Viene instalado al añadir al IDE de Arduino el soporte para la placa NodeMCU.
* IAQcore: Librería para la lectura del **sensor de calidad de aire** a través de una función que devuelve la cantidad de partículas por millón de dióxido de carbono en el aire. [[maarten-pennings]](https://github.com/maarten-pennings/iAQcore)
* NTPClient -> Aporta capacidad para medir el tiempo que pasa, y así implementar lógica basada en timers. Se instala desde el gestor de arduino, el nombre del paquete es ntpclient. [[ntpclient]](https://github.com/arduino-libraries/NTPClient/blob/master/NTPClient.h )
* PubSubClient.h -> Esta librería nos da funcionalidad **MQTT**, necesaria para conectarse a Thingsboard y enviarle los datos de los sensores. Se busca como PubSubClient. [[https://pubsubclient.knolleary.net/]](https://pubsubclient.knolleary.net/) [[knollery GitHub]](https://github.com/knolleary/pubsubclient) 
* SHTSensor.h -> Facilita el uso del sensor **SHTXX**. Nos facilitará el uso y la configuración de sus parámetros. Se busca como arduino-sht. 
* VEML7700: librería externa para la lectura del **sensor de luminosidad** a través de una función preparada. [[adafruit]](https://github.com/adafruit/Adafruit_VEML7700)
* WiFiUdp.h -> Viene instalado al añadir al IDE de Arduino el soporte para la placa NodeMCU.
* Wire.h -> Se utiliza para dar soporte al protocolo de **I2C**. Viene instalado por defecto en el IDE.


## Framework
* Expressif IDF programming guide. [[espressif]](https://docs.espressif.com/projects/esp-idf/en/latest/)

## Implementaciones
[[SBC1901]](https://github.com/btabuenca/SBC-Pot/tree/master/src-arduino) 
[[SBC1903]](https://github.com/btabuenca/MA-Z/tree/master/Arduino)
[[SBC1904]](https://github.com/btabuenca/sbc-1/tree/master/esp32)
[[SBC1905]](https://github.com/btabuenca/espmaceta)
[[SBC1908]](https://github.com/btabuenca/ESP-Stream)
[[SBC1910]](https://github.com/btabuenca/CultivoHidroponico)
[[SBC19JV]](https://github.com/btabuenca/Sistema-de-contaminacion-del-aire)



