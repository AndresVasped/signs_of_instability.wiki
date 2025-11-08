### ⚙️ restricciones Tecnicas
El desarrollo del prototipo se llevó a cabo bajo una serie de restricciones técnicas deliberadas, que si bien definieron el alcance inicial, también orientaron la creatividad hacia una solución efectiva y focalizada.

Durante el desarrollo del sistema de monitoreo IoT, trabajamos bajo las siguientes restricciones técnicas establecidas:

### **1. Microcontrolador y Medición**
- **Restricción**: Emplear microcontrolador (ESP32/Arduino)
- **Restricción**: Implementar una raspberrypi como Gateway IOT
- **Restricción**: Medición desde rutina de servicio de interrupción (ISR) o hilo diferente al principal
- **Solución Implementada**:
  - Utilizamos **ESP32** como plataforma principal junto a la raspberrypi 
  - Implementamos **FreeRTOS** para gestión de múltiples tareas y una base de datos SQLite para poder almacenar los datos y gestionarlos
  - Creamos **hilos independientes** para lectura de sensores (MPU6050, humedad, lluvia)
  - Diseñamos **interrupciones por hardware** para eventos críticos

### **2. Notificación "In Situ"**
- **Restricción**: Alarma física, visualización de variables en tiempo real dentro de WLAN y una pagina en nube.
- **Solución Implementada**:
  - **Alarma física**: Buzzer acústico y LEDs indicadores de estado
  - **Visualización local**: Pantalla LCD para mostrar valores en tiempo real
  - **Comunicación WLAN**: Servidor web embebido en ESP32 para acceso local junto a una inteligencia artificial para consejos.
  - **Plataforma en nube**: Empleamos una plataforma en nube (Ubidots) acceso remoto desde cualquier parte del mundo.

### **3. Tablero de Control Local - Restricción Crítica**
- **Restricción**: Servidor web embebido en ESP32, acceso exclusivo a WLAN de la Alcaldía
- **Restricción**: **uso de MQTT y base de datos SQLite** 
- **Solución Implementada**:

#### **MQTT**
Utilizamos el broker Mosquitto para poder gestionar el envio de datos mediante la esp32 y publicarlos 
tanto para la pagina local como para la base de datos
su implementacion fue la siguiente:

```c
esp_mqtt_client_subscribe(client, "esp32/sensors", 0);
int len=json_structure();
esp_mqtt_client_publish(client,"esp32/sensors",json_buffer,len,0,0);
ESP_LOGI("MQTT", "Publicado correctamemte", len);
vTaskDelay(pdMS_TO_TICKS(2000));
```

Nos suscribimos primero al topic y mediante una estructura de un json hacemos el envio de datos en tiempo real

**Inteligencia Artificial**
Utilizando la API de gemini utilizamos su modelo de inteligencia artificial para poder dar recomendaciones acerca de los distintos datos que le proporcionan los sensores, el prompt utilizando fue el siguiente:

**En mayo de 2025, las fuertes precipitaciones en regiones como Tabio y Cajicá (Cundinamarca) generaron múltiples deslizamientos de 
        tierra y colapsos viales, especialmente en el sector La Alquería. Estos eventos provocaron el cierre total de vías, afectaron alrededor de 50 
        viviendas y dejaron más de 2.200 familias damnificadas. En total, 19 municipios entraron en alerta roja.
        La detección temprana de deslizamientos de tierra es fundamental para minimizar daños y proteger a las comunidades en zonas de alto riesgo.
        A continuación, se presentan los datos actuales de sensores: 
        Humedad: (humedad), Intensidad de lluvia: (lluvia) ,Inclinación total:(inclinacionTotal) ,Roll:(roll) ,Pitch:(pitch)
        Con base en esta información, analiza los datos y genera un breve mensaje que indique el nivel de riesgo , una observación 
        y una recomendacion general sobre la estabilidad del terreno.**

los textos en parentesis son los datos proporcionados, estas recomendaciones por Inteligencia Artificial se lanzan al captar una posible precipitación.


**Algoritmos de Procesamiento**

Cálculo de Orientación (Roll y Pitch):

![Imagen de WhatsApp 2025-08-19 a las 16 36 00_48c31e97](https://github.com/user-attachments/assets/53586521-45fd-473d-9393-6fffddafccdb)


## 🎯 que es Roll, Pitch y Yaw (Ángulos de orientación)?

**🔄 Roll (Eje X)**
Es la **inclinación lateral** del objeto, como cuando un avión gira sus alas hacia un lado.  
👉 Útil para detectar si un dispositivo está ladeado hacia la **derecha o izquierda**.

**⬆️⬇️ Pitch (Eje Y)**
Es la **inclinación hacia adelante o atrás**, como cuando un avión sube o baja el morro.  
👉 Permite medir la **inclinación frontal**, útil para detectar si un dispositivo se inclina hacia adelante o atrás.

**🧭 Yaw (Eje Z)**
Es la **rotación horizontal** o giro sobre sí mismo, como girar un avión hacia la izquierda o derecha sin inclinarlo.  
👉 Si bien este es muy importante no lo utilizaremos en nuestro proyecto.

---

## 🧠 ¿Por qué son útiles en el proyectp?

Estos ángulos permiten describir la **orientación completa en el espacio 3D**.  
En este proyecto:

- **Pitch y Roll** ayudan a detectar **inclinaciones y hacia donde es el movimiento** en superficies.

Para el proyecto use un sistema de direcciones cardinales donde:

- **Roll negativo** → Este
- **Roll positivo** → Oeste
- **Pitch negativo** → Sur
- **Pitch positivo** → Norte

---

Adicionalmente calcule una inclinacion absoluta utilizando pitagoras.

**📐 Inclinación Absoluta**

```c
float inclinacionTotal = sqrt(roll * roll + pitch * pitch);
```

## 🚨 Lógica de Alertas

El sistema activa **protocolos de emergencia** cuando se detectan las siguientes condiciones combinadas:

### ⚠️ Condiciones de Riesgo

 PRECAUCIÓN (Riesgo 30-50%)
Condiciones:

Inclinación: 5°-10° (30% riesgo)

Humedad suelo: 60%-75% (35% riesgo)

Intensidad lluvia: 4-8 mm/h (40% riesgo)

Vibración: 0.1-0.3g (25% riesgo)

Activación cuando: 2 de 4 sensores en rango de precaución

🟠 ALERTA (Riesgo 51-75%)
Condiciones:

Inclinación: 11°-20° (60% riesgo)

Humedad suelo: 76%-85% (65% riesgo)

Intensidad lluvia: 9-15 mm/h (70% riesgo)

Vibración: 0.4-0.6g (55% riesgo)

Activación cuando: 3 de 4 sensores en rango de alerta O 2 sensores en crítico

🔴 CRÍTICO (Riesgo 76-100%)
Condiciones:

Inclinación: >20° (85% riesgo)

Humedad suelo: >85% (90% riesgo)

Intensidad lluvia: >15 mm/h (80% riesgo)

Vibración: >0.6g (75% riesgo)

Activación cuando: 2+ sensores en rango crítico O 3+ sensores en alerta/crítico

## 🛠️ Respuesta del Sistema

Nuestro sistema implementa un mecanismo de alertas escalonado que clasifica el riesgo en tres niveles, cada uno con sus respectivas acciones y tiempos de evaluación:

#### Precuacion: 
- **Condición**: Datos que indican una situación no crítica pero que requieren atención
- **Evaluación**: Monitoreo continuo durante **30 segundos** (equivalente a 30-60 minutos en escenario real)
- **Acciones Visuales**:
  - LED parpadeante como indicador preventivo
  - Notificación en la aplicación web
- **Escalación**: Si persiste después del período de evaluación → **LED rojo fijo + activación de buzzer**

#### Alerta: 
- **Condición**: Datos que representan un **riesgo medio** con potencial de afectación
- **Evaluación**: Análisis continuo durante **60 segundos** (equivalente a 4-6 horas en escenario real)
- **Acciones Implementadas**:
  - LED parpadeante como indicador preventivo
  - Notificación prioritaria en el dashboard web
  - Activación intermitente del buzzer
- **Monitoreo**: Seguimiento intensivo de variables críticas durante el período de evaluación

#### Critico:
- **Condición**: Datos que indican **riesgo inminente** con potencial de daño significativo
- **Evaluación**: Análisis máximo durante **120 segundos** (equivalente a tiempo real según protocolos de emergencia)
- **Acciones Inmediatas**:
  - LED rojo de alta intensidad
  - Buzzer en modo continuo de alta frecuencia
  - Notificación de emergencia en aplicación web
- **Respuesta**: Activación de todos los protocolos de seguridad del sistema