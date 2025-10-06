# Introducción

Este proyecto desarrolla una solución IoT basada en el microcontrolador ESP32, cuyo propósito es permitir la configuración dinámica de la red WiFi sin necesidad de reprogramar el dispositivo. La solución busca ser amigable, flexible y escalable, garantizando que cualquier usuario final pueda configurar fácilmente los parámetros de conexión de red mediante una interfaz sencilla.

El sistema ha sido diseñado bajo buenas prácticas de ingeniería de software y hardware, incorporando documentación técnica, diagramas, pruebas de validación y herramientas de apoyo para asegurar su correcto funcionamiento y replicabilidad.

# Requisitos del Proyecto

- Iniciar en **modo AP** si no hay credenciales guardadas.
- Ofrecer interfaz web para ingresar SSID y contraseña.
- Guardar credenciales en memoria no volátil.
- Reconexión automática a la red configurada.
- Mecanismo de **reset** para nueva configuración.
- Documentación técnica: código comentado, esquemáticos, UML.
- Documentación de endpoints REST + colección Postman.
- Wiki/README en GitHub con todos los entregables.
- Profesor **fabianpaeri** agregado como colaborador.
Funcionalidades Principales

- Configuración dinámica de WiFi: El dispositivo no requiere ser reprogramado para conectarse a una nueva red.

- Portal cautivo / Interfaz Web Local: El usuario puede acceder a un portal de configuración donde ingresa el SSID y la contraseña de la red deseada.

- Almacenamiento en memoria no volátil: Las credenciales ingresadas se guardan en EEPROM o SPIFFS, garantizando que no se pierdan incluso tras reinicios o cortes de energía.

- Reconexión automática: El ESP32 se reconecta de forma automática a la red configurada cada vez que se enciende o reinicia.

- Modo AP de arranque: Si no se encuentran credenciales guardadas, el dispositivo inicia en modo punto de acceso (AP) para permitir la configuración inicial.

- Mecanismo de reseteo de configuración: Se proporciona un método para borrar credenciales previas y permitir al usuario conectarse a una nueva red.

- Endpoints REST documentados: Se implementan y documentan endpoints REST para interacción con el dispositivo (URL, headers, queries, payloads y respuestas).

- Colección Postman: Se incluye una colección en Postman para pruebas rápidas de los endpoints disponibles.

- Documentación técnica y diagramas: El proyecto incorpora diagramas UML de secuencia, esquemáticos de conexión y diagramas adicionales para comprender la arquitectura.

 - Repositorio GitHub estructurado: Todo el código, documentación y pruebas están organizados en un repositorio con README, Wiki y colección de pruebas.

# Arquitectura del Sistema

## Hardware
- Microcontrolador ESP32.
- Botón físico para reset.
- Alimentación por USB.

## Software
- **Arduino IDE**.
- Librerías: WiFi.h, WebServer.h, EEPROM.h/SPIFFS.h.
- Servidor web embebido en ESP32.
- Portal cautivo para configuración.
- Endpoints REST para consulta y reset.

# Diagramas Técnicos

## UML de Secuencia
Endpoints REST

El sistema implementa una serie de endpoints REST que permiten interactuar con el ESP32 para gestionar la configuración de la red WiFi y el estado del dispositivo.

📋 Endpoints disponibles

GET /status

Descripción: Devuelve el estado actual de la red WiFi a la que está conectado el ESP32.

Parámetros: Ninguno.

Respuesta (JSON):

{
  "ssid": "MiRedWiFi",
  "status": "connected"
}


POST /config

Descripción: Permite configurar un nuevo SSID y contraseña para conectarse a una red WiFi.

Parámetros (body JSON):

{
  "ssid": "NombreDeRed",
  "password": "ContraseñaDeRed"
}


Respuesta (JSON):

{
  "message": "Credenciales recibidas correctamente",
  "status": "reconnecting"
}


POST /reset

Descripción: Elimina las credenciales almacenadas y reinicia el ESP32 en modo AP para permitir una nueva configuración.

Parámetros: Ninguno.

Respuesta (JSON):

{
  "message": "Credenciales eliminadas. El dispositivo ha vuelto al modo AP."
}
POST /config

Descripción: Configura el SSID y la contraseña de la red WiFi.

Parámetros (body JSON):

{
  "ssid": "NombreDeRed",
  "password": "ContraseñaDeRed"
}


Respuesta (JSON):

{
  "message": "Credenciales recibidas correctamente",
  "status": "reconnecting"
}


Ejemplo con cURL

curl -X POST http://<ip_esp32>/config \
     -H "Content-Type: application/json" \
     -d '{"ssid": "MiRedWiFi", "password": "12345678"}'

3. POST /reset

Descripción: Elimina las credenciales almacenadas y reinicia el dispositivo en modo AP.

Parámetros: Ninguno.

Respuesta (JSON):

{
  "message": "Credenciales eliminadas. El dispositivo ha vuelto al modo AP."
}


 Ejemplo con cURL

curl -X POST http://<ip_esp32>/reset

Uso con Postman

El repositorio incluye una colección Postman con los siguientes elementos:

GET /status → Verifica el estado de la red.

POST /config → Envía nuevas credenciales de red.

POST /reset → Restablece las credenciales y reinicia el AP.

Solo necesitas importar la colección y reemplazar la variable {{ip_esp32}} con la dirección IP de tu dispositivo.
