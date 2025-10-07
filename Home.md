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

## 🧩 Diagramas UML

<img width="3840" height="2190" alt="mermaid-ai-diagram-2025-10-06-051144" src="https://github.com/user-attachments/assets/457a1ab1-b19b-4f95-8713-9c6a6db92f52" />

El **diagrama UML** muestra la estructura general del sistema y cómo se relacionan sus partes.  
Permite entender de forma visual los módulos principales, sus funciones y las conexiones entre ellos.  
Ayuda a comprender la organización del proyecto y la interacción entre componentes.

## 🧩 Diagrama de Clases

<img width="3840" height="3049" alt="mermaid-ai-diagram-2025-10-06-231003" src="https://github.com/user-attachments/assets/d1916530-9b31-4c2b-bbce-e48973adcf53" />

El **diagrama de clases** representa la estructura lógica del código del proyecto.  
Muestra las principales clases o módulos del sistema (por ejemplo: `WiFiManager`, `WebServerHandler`, `StorageManager`) y las relaciones entre ellas (herencia, composición o dependencia).

**Permite comprender:**
- Qué hace cada parte del programa.  
- Cómo interactúan los diferentes módulos del ESP32.  
- La organización general del software.

## 🧩 Diagrama de secuencia

<img width="2814" height="3840" alt="mermaid-ai-diagram-2025-10-06-231445" src="https://github.com/user-attachments/assets/af048d4a-61db-4c14-8162-96a6bd92b2f2" />

El **diagrama de secuencia** describe el flujo de interacción temporal entre los componentes del sistema.  
Explica paso a paso cómo se comunican el **usuario**, el **servidor web del ESP32**, el **módulo WiFi**, y la **memoria de almacenamiento** cuando ocurre un proceso, como la **configuración inicial o reconexión de red**.

**Ayuda a visualizar:**
- El orden en el que se ejecutan los eventos.  
- Qué mensajes o peticiones HTTP se envían.  
- Cómo fluye la información dentro del sistema.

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
```
El **diagrama de flujo** explica el proceso lógico que sigue el ESP32 al iniciar.  
Muestra desde el encendido del dispositivo, la verificación de credenciales guardadas, el arranque en modo AP, el ingreso de nuevas credenciales, hasta la conexión final a la red WiFi configurada.

**Ilustra:**
- Las decisiones condicionales del sistema.  
- Los pasos secuenciales en la conexión.  
- El comportamiento del ESP32 durante el inicio y reconexión.

## 🧩 Diagrama de Componentes

```mermaid
graph TD
A[👤 Usuario] -->|Accede vía WiFi| B[🌐 Interfaz Web ESP32]
B -->|Envía SSID y Password| C[💾 Módulo de Almacenamiento]
C -->|Guarda credenciales| D[📶 Módulo WiFi]
D -->|Conecta a Internet| E[(🌍 Red WiFi)]
B -->|Expone endpoints REST| F[🔗 Cliente REST o Postman]

style A fill:#f2f2f2,stroke:#333,stroke-width:1px
style B fill:#b3e6ff,stroke:#333,stroke-width:1px
style C fill:#ffe6b3,stroke:#333,stroke-width:1px
style D fill:#b3ffcc,stroke:#333,stroke-width:1px
style E fill:#d9d9d9,stroke:#333,stroke-width:1px
style F fill:#d9b3ff,stroke:#333,stroke-width:1px
```
El **diagrama de componentes** representa la relación entre las partes físicas y lógicas del sistema IoT.  
Muestra cómo el **usuario** interactúa con la **interfaz web del ESP32**, que a su vez se comunica con el **módulo de almacenamiento** para guardar las credenciales y con el **módulo WiFi** para establecer la conexión a la red.  
También ilustra cómo el dispositivo expone **endpoints REST** que pueden ser utilizados desde herramientas externas como **Postman**.

# Análisis de Resultados

<img width="902" height="732" alt="image" src="https://github.com/user-attachments/assets/6d820f69-af92-4b21-be96-31a840ce2d3b" />

Durante las pruebas realizadas, el sistema desarrollado demostró cumplir con los objetivos planteados de conexión dinámica a una red WiFi mediante el uso del microcontrolador ESP32.

En la fase inicial, al no contar con credenciales almacenadas, el dispositivo inició correctamente en modo Access Point (AP) bajo el SSID ESP32_ConfigAP, mostrando la interfaz web de configuración. A través de esta interfaz, el usuario ingresó el SSID “REALES” y su respectiva contraseña, los cuales fueron almacenados de forma segura en la memoria no volátil (NVS) del ESP32.

Una vez guardadas las credenciales, el dispositivo intentó la conexión automática a la red especificada. El resultado se evidenció en el monitor serial con el siguiente mensaje:

<img width="412" height="119" alt="image" src="https://github.com/user-attachments/assets/da08def1-d3eb-4cca-8983-3174cad07cc6" />

Este mensaje confirma que el proceso de conexión fue exitoso y que el ESP32 obtuvo correctamente una dirección IP asignada por el router de la red doméstica.

Adicionalmente, se verificó que el portal cautivo funcionó adecuadamente, redirigiendo al usuario hacia la página de configuración cuando el dispositivo estaba en modo AP. También se comprobó que, tras reiniciar el módulo, este reconecta automáticamente a la red previamente configurada sin necesidad de volver a ingresar los datos.

En conjunto, los resultados demuestran que el sistema cumple con los siguientes aspectos técnicos:

✅ Inicialización en modo AP cuando no existen credenciales guardadas.

✅ Configuración dinámica mediante interfaz web accesible desde cualquier navegador.

✅ Almacenamiento persistente de credenciales en la memoria NVS.

✅ Reconexión automática tras reinicio o pérdida temporal de conexión.

✅ Asignación de dirección IP y funcionamiento correcto en modo estación (STA).

# Conclusiones

El desarrollo del sistema IoT basado en ESP32 permitió implementar con éxito una solución dinámica, segura y flexible para la configuración de redes WiFi sin necesidad de reprogramar el dispositivo. A lo largo del proyecto se validó que la arquitectura propuesta cumple los requisitos funcionales y técnicos definidos, ofreciendo una experiencia sencilla y confiable para el usuario final.

La integración de los módulos de conexión WiFi, servidor web y almacenamiento no volátil (NVS) demostró una correcta interacción entre hardware y software, garantizando la persistencia de las credenciales y la reconexión automática al reiniciar el dispositivo. Asimismo, la interfaz web implementada en modo Access Point (AP) facilitó la configuración inicial de manera intuitiva, cumpliendo con el objetivo de eliminar la necesidad de modificar el código o volver a cargar el firmware para cambiar de red.

El uso de endpoints REST y la colección Postman añadieron una capa de interoperabilidad importante, permitiendo la comunicación con servicios externos y el control del dispositivo mediante peticiones HTTP. Esto posiciona el proyecto como una base sólida para futuras ampliaciones en el ámbito del Internet de las Cosas (IoT), como el monitoreo remoto, la automatización del hogar o la integración con plataformas en la nube.

En conclusión, el proyecto alcanzó plenamente sus objetivos al ofrecer una solución modular, escalable y documentada. Los resultados experimentales evidencian que el sistema es capaz de autoconfigurarse, almacenar datos de forma persistente y reconectarse automáticamente, validando su funcionamiento bajo las condiciones esperadas. Este trabajo sienta las bases para el desarrollo de sistemas IoT más complejos y autónomos, enfocados en la usabilidad, conectividad y confiabilidad.