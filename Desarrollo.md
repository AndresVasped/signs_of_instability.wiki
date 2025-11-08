## Resumen del Proyecto

El desarrollo del sistema IoT comprendió varias etapas clave: implementación de una arquitectura sólida y escalable, refactorización del código aplicando buenas prácticas de programación para sistemas embebidos, desarrollo de una aplicación web para monitoreo en tiempo real, e implementación física del sistema con el diseño de cableado propuesto.

A continuación detallamos cada etapa del desarrollo:

## 🏗️ Arquitectura del Sistema

Implementamos una arquitectura por capas que facilita el mantenimiento y la escalabilidad del sistema. Cada capa tiene responsabilidades específicas:

### **Capa de Presentación (UI)**
- **Función**: Visualizar los datos de manera intuitiva para el usuario final tanto en una red WLAN como en nube
- **Tecnologías**: Framework Vue.js con JavaScript y Ubidots
- **Característica**: La ESP32 funciona como servidor web, sirviendo la interfaz y recibiendo solicitudes

### **Capa de Aplicación**
- **Responsabilidad**: Preparar y estructurar los datos para su visualización
- **Implementación**: Por medio de MQTT recibir los datos y distribuirlos
- **Función clave**: Transformar datos crudos en formatos consumibles por el frontend y base de datos

### **Capa de Lógica de Negocio**
- **Propósito**: Interpretar y procesar los datos según reglas específicas del dominio
- **Ejemplos**: 
  - Sistema de alertas basado en umbrales de sensores
  - Toma de decisiones automáticas según lecturas de sensores
  - Gestión de estados del sistema

### **Capa de Acceso a Datos**
- **Función**: Comunicación directa con sensores y actuadores
- **Responsabilidades**:
  - Lectura de datos desde sensores (MPU6050, humedad, lluvia)
  - Envío de comandos a actuadores (LEDs, LCD, buzzer)
  - Gestión de protocolos de comunicación

### **Capa de Hardware**
- **Componentes**:
  - Microcontrolador ESP32 y Raspberry Pi
  - Sensores: MPU6050 (acelerómetro/giroscopio), sensor de lluvia, sensor de humedad de tierra
  - Actuadores: Pantalla LCD, LEDs indicadores, buzzer acústico

**Perspectiva Arquitectónica**: Esta estructura sigue principios similares al modelo OSI, donde cada capa se acerca progresivamente al usuario final, facilitando futuras expansiones y mantenimiento del sistema.

## 🔄 Refactorización del Código

Realizamos una profunda refactorización del código inicial, organizándolo en módulos especializados:



### **Ventajas de la Arquitectura Modular**

- **Encapsulamiento**: Cada módulo maneja responsabilidades específicas
- **Mantenibilidad**: Cambios en un módulo no afectan a los demás
- **Legibilidad**: Código organizado y fácil de entender
- **Escalabilidad**: Nuevas funcionalidades se añaden como módulos independientes

### **Función de los Archivos Header (.h)**

Los archivos `.h` en C funcionan como interfaces que:
- Declaran funciones y estructuras de datos
- Gestionan inclusión de librerías
- Definen constantes y configuraciones (puertos GPIO, direcciones I2C)
- Facilitan la comunicación entre módulos a través del `main.c`

### **Cumplimiento de Principios SOLID en C**

Aunque C no es un lenguaje orientado a objetos, aplicamos principios análogos:
- **Responsabilidad Única**: Cada módulo tiene una única responsabilidad
- **Abierto/Cerrado**: El sistema permite extensiones sin modificar código existente
- **Segregación de Interfaces**: Módulos especializados para tareas específicas

## 🌐 Desarrollo de Aplicación Web

Creamos dos aplicativos web con las siguientes características:

### **Funcionalidades Principales**
- Visualización en tiempo real de datos de sensores
- Dashboard interactivo con gráficos y métricas
- Sistema de notificaciones para alertas
- Interfaz responsive para acceso desde cualquier dispositivo
- Capacidad de enviar comandos a la ESP32 solo accesible para la pagina WLAN

### **Tecnologías Utilizadas**
- **Frontend**: Vue.js con componentes reactivos y Ubidots como aplicativo en nube
- **Comunicación**: MQTT, donde el broker sera el encargado de publicar los datos a aquellos sistemas suscritos
- **Estilos**: Framework CSS para interfaz moderna y usable

## 🔌 Implementación Final

### **Plataforma Hardware**
- Microprocesador Raspberrypi como servidor encargado de distribuir los datos enviados por la esp32
- Microcontrolador ESP32 como núcleo del sistema
- Comunicación I2C para sensores
- Interface GPIO para actuadores
- Conectividad WiFi para comunicación web

## Diagrama del cableado
<img width="983" height="647" alt="image" src="https://github.com/user-attachments/assets/dae9b8bb-7381-48b1-b492-5c71eb918cd1" />