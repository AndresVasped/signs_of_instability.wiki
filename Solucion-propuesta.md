## 2. restricciones de diseño, arquitectura, diagramas, estándares aplicados.

### ⚙️ restricciones de diseño
El desarrollo del prototipo se llevó a cabo bajo una serie de restricciones técnicas deliberadas, que si bien definieron el alcance inicial, también orientaron la creatividad hacia una solución efectiva y focalizada.
1. **Restricciones de Comunicación:** La principal limitación fue la **ausencia de protocolos de comunicación remota** como **HTTPS**, **LoRa** o **MQTT**. Esta restricción impidió el envío de alertas a distancia o la integración con plataformas en la nube en tiempo real.
Para suplir esta carencia, se optó por un sistema de **alertas in situ (locales)**. Se empleó una pantalla **LCD 16x2** para mostrar mensajes de estado y valores de las mediciones, complementado con un sistema de **LEDs** (como, verde: estable, rojo: alerta). Esta solución garantiza que las advertencias sean inmediatas y perceptibles directamente en el lugar del riesgo, sin depender de infraestructura de red.

2. **Restricciones de Sensórica:** Si bien el sensor **MPU6050** (acelerómetro y giroscopio) resultó ser una pieza central para la detección de **inclinación** y **vibraciones** del terreno, el proyecto operó con un **conjunto limitado de sensores**.
Esta limitación nos impidió medir otras variables críticas con mayor precisión, como la presión de poro del agua en el suelo o la saturación de humedad, para lo cual existen sensores especializados en geotecnia. Sin embargo, esta restricción se abordó como un desafío para **optimizar al máximo la data obtenida** del MPU6050 y los sensores de humedad/lluvia disponibles, desarrollando algoritmos que interpretaran su comportamiento de manera conjunta para inferir el estado del talud.

## **🏗️ Arquitectura propuesta**

### **Hardware**

 El sistema se construyó alrededor del **microcontrolador ESP32**, seleccionado por su potencia de procesamiento y versatilidad para aplicaciones IoT.  

 **🧩 Componentes periféricos integrados:**

- **MPU6050**: Sensor de movimiento que funciona mediante el protocolo I2C, utilizado para obtener datos de inclinación y vibraciones mediante su acelerómetro integrado.  
- **Sensor de Humedad**: Proporciona mediciones analógicas de la humedad del suelo, transmitiendo datos continuos a la ESP32.  
- **Sensor de Lluvia**: Ofrece una salida digital binaria (presencia/ausencia de precipitación).  

**⚡ Actuadores:**
- 💡 **Dos LEDs (rojo/verde)** para indicaciones visuales de estado.  
- 📺 **Pantalla LCD 16x2** mediante I2C para mostrar mensajes detallados de advertencia y dirección.  

## **Software**


El sistema se implementó en lenguaje **C** utilizando el framework ESP-IDF, seleccionado por el control granular que ofrece sobre el hardware en comparación con entornos más simplificados como Arduino.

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

Esta inclinacion absoluta es la que utilizaremos para posteriormente medir la logica de alerta.

**🔊 Detección de Vibraciones**

Para la deteccion de vibraciones simplemente calcule pitagoras a los tres valores que me da el acelerometro.

```c
float vibracion = sqrt(ax * ax + ay * ay + az * az);
```

## 🚨 Lógica de Alertas

El sistema activa **protocolos de emergencia** cuando se detectan las siguientes condiciones combinadas:

### ⚠️ Condiciones de Riesgo

- **Humedad ≥ 50%** + **Inclinación > 10.0°**
- **Humedad > 60%** + **Lluvia detectada**
- **Inclinación > 20.0°** + **Vibraciones ≥ 0.3g**
- **Humedad ≥ 80%** + **Vibraciones ≥ 0.8g**
- **Lluvia detectada** + **Vibraciones > 2.0g**

---

## 🛠️ Respuesta del Sistema

- 🔴 **Enciende el LED rojo**
- 📺 **Muestra mensaje específico en LCD indicando zona de riesgo**
- 🟢 **Mantiene el LED verde encendido en condiciones normales**

## 🚀 Diagramas del sistema

### 🧠 Diagrama del hardware

<img width="800" height="600" alt="diagrama hardware" src="https://github.com/user-attachments/assets/e971999a-988a-47d0-ac0f-b8176f8cc06f" />


### 🧾 Diagrama del Software

<img width="900" height="600" alt="diagrama software" src="https://github.com/user-attachments/assets/4c9394c0-6b54-4605-8533-97f417535285" />




