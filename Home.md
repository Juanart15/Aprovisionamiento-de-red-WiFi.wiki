# Introducción

Este proyecto desarrolla una solución IoT basada en el microcontrolador ESP32, cuyo propósito es permitir la configuración dinámica de la red WiFi sin necesidad de reprogramar el dispositivo. La solución busca ser amigable, flexible y escalable, garantizando que cualquier usuario final pueda configurar fácilmente los parámetros de conexión de red mediante una interfaz sencilla.

El sistema ha sido diseñado bajo buenas prácticas de ingeniería de software y hardware, incorporando documentación técnica, diagramas, pruebas de validación y herramientas de apoyo para asegurar su correcto funcionamiento y replicabilidad.

# Requisitos del Proyecto

- Iniciar en **modo AP** si no hay credenciales guardadas.  
- Ofrecer interfaz web para ingresar SSID y contraseña.  
- Guardar credenciales en memoria no volátil (EEPROM o SPIFFS).  
- Reconexión automática a la red configurada.  
- Mecanismo de **reset** para nueva configuración.  
- Documentación técnica con diagramas y esquemáticos.  
- Endpoints REST documentados y colección Postman.  
- Wiki/README con todos los entregables y evidencias.

# Funcionalidades Principales

- **Configuración dinámica de WiFi**: El dispositivo no requiere ser reprogramado para conectarse a una nueva red.
- **Portal cautivo / Interfaz Web Local**: El usuario puede acceder a un portal de configuración donde ingresa el SSID y la contraseña de la red deseada.
- **Almacenamiento en memoria no volátil**: Las credenciales ingresadas se guardan en EEPROM o SPIFFS, garantizando que no se pierdan incluso tras reinicios o cortes de energía.
- **Reconexión automática:** El ESP32 se reconecta de forma automática a la red configurada cada vez que se enciende o reinicia.
- **Modo AP de arranque:** Si no se encuentran credenciales guardadas, el dispositivo inicia en modo punto de acceso (AP) para permitir la configuración inicial.
- **Mecanismo de reseteo de configuración:** Se proporciona un método para borrar credenciales previas y permitir al usuario conectarse a una nueva red.
- **Endpoints REST documentados:** Se implementan y documentan endpoints REST para interacción con el dispositivo (URL, headers, queries, payloads y respuestas).
- **Colección Postman:** Se incluye una colección en Postman para pruebas rápidas de los endpoints disponibles.
- **Documentación técnica y diagramas:** El proyecto incorpora diagramas UML de secuencia, esquemáticos de conexión y diagramas adicionales para comprender la arquitectura.
 - **Repositorio GitHub estructurado:** Todo el código, documentación y pruebas están organizados en un repositorio con README, Wiki y colección de pruebas.

# Arquitectura del Sistema

El sistema está compuesto por tres módulos principales:

### 1️⃣ Módulo de Conexión WiFi
- Administra la conexión a la red.  
- Guarda y recupera credenciales desde memoria.  
- Supervisa y reporta el estado de conexión.

### 2️⃣ Módulo Web Server
- Inicia un servidor HTTP en modo AP.  
- Muestra una interfaz HTML para configuración de red.  
- Expone endpoints REST para interacción externa.

### 3️⃣ Módulo de Almacenamiento
- Utiliza **EEPROM** o **SPIFFS** para guardar SSID y contraseña.  
- Permite lectura, escritura y validación de datos.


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
Arquitectura del Sistema

El sistema se basa en:
ESP32 como controlador IoT.
Modo AP para configuración inicial.
Memoria EEPROM/SPIFFS para almacenamiento de credenciales.
Endpoints REST expuestos para gestión y reconfiguración.
Colección Postman para validación de servicios.

 Documentación Técnica
Endpoints REST
1. GET /status

Devuelve el estado de la red WiFi.

{
  "ssid": "MiRedWiFi",
  "status": "connected"
}


 Ejemplo con cURL:

curl -X GET http://<ip_esp32>/status

2. POST /config

Configura un nuevo SSID y contraseña.

Body (JSON):

{
  "ssid": "NombreDeRed",
  "password": "ContraseñaDeRed"
}


Respuesta:

{
  "message": "Credenciales recibidas correctamente",
  "status": "reconnecting"
}


Ejemplo con cURL:

curl -X POST http://<ip_esp32>/config \
     -H "Content-Type: application/json" \
     -d '{"ssid": "MiRedWiFi", "password": "12345678"}'

3. POST /reset

Elimina credenciales y reinicia en modo AP.

Respuesta:

{
  "message": "Credenciales eliminadas. El dispositivo ha vuelto al modo AP."
}


 Ejemplo con cURL:

curl -X POST http://<ip_esp32>/reset

 Uso con Postman

El repositorio incluye una colección Postman con los endpoints:

GET /status

POST /config

POST /reset

## Diagramas UML

<img width="3840" height="2190" alt="mermaid-ai-diagram-2025-10-06-051144" src="https://github.com/user-attachments/assets/457a1ab1-b19b-4f95-8713-9c6a6db92f52" />


## Diagrama de Clases

<img width="3840" height="3049" alt="mermaid-ai-diagram-2025-10-06-231003" src="https://github.com/user-attachments/assets/d1916530-9b31-4c2b-bbce-e48973adcf53" />

## Diagrama de secuencia

<img width="2814" height="3840" alt="mermaid-ai-diagram-2025-10-06-231445" src="https://github.com/user-attachments/assets/af048d4a-61db-4c14-8162-96a6bd92b2f2" />

## 🧩 Flujo de Conexión (Paso a Paso)

```mermaid
flowchart TD
A[Encendido del ESP32] --> B{¿Existen credenciales guardadas?}
B -- No --> C[Iniciar en modo AP]
C --> D[Mostrar portal cautivo de configuración]
D --> E[Usuario ingresa SSID y contraseña]
E --> F[Guardar datos en EEPROM/SPIFFS]
F --> G[Reiniciar y conectar a la red]
B -- Sí --> G[Intentar conexión a red configurada]
G --> H{¿Conexión exitosa?}
H -- Sí --> I[Modo Cliente WiFi activo]
H -- No --> C







