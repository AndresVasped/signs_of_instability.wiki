# 📘 Proyecto: Signs of instability

## 1. Resumen general, motivación y justificación

### 📖 Resumen  
Este proyecto de IoT se desarrolla como respuesta a la crítica situación generada por las fuertes precipitaciones, como las ocurridas en mayo de 2025 en Cundinamarca, que provocaron deslizamientos de tierra, colapsos viales y miles de familias damnificadas. La detección temprana de estos eventos es fundamental para minimizar daños y proteger a las comunidades en zonas de alto riesgo.

El propósito central de este trabajo fue diseñar e implementar un prototipo de bajo costo capaz de predecir, de la forma más precisa posible dentro de sus limitantes, la inestabilidad en taludes (pendientes naturales o artificiales) en la región de Sabana Centro-Cundinamarca. El sistema se basa en el monitoreo continuo de variables físicas clave —como desplazamiento horizontal, vertical, precipitación, lluvia, vibraciones y humedad del suelo— que son indicadores de movimientos potenciales.

A través de una red de sensores inalámbricos conectados a una ESP32, los datos se capturan y transmiten a un LCD16X2. El prototipo busca identificar señales tempranas de alerta, permitiendo la activación de protocolos de emergencia con antelación. Si bien el proyecto enfrentó ciertas limitaciones, sienta las bases técnicas para una solución innovadora y escalable de alerta temprana, contribuyendo a la gestión proactiva del riesgo de deslizamientos en la región.

### 💡 Motivación  
Más allá del objetivo principal de mitigar un problema real, el desarrollo de este prototipo estuvo motivado por una potente vertiente de aprendizaje técnico. El proyecto sirvió como una plataforma práctica para dominar el manejo integral del microcontrolador **ESP32**, explorando sus puertos y capacidades de comunicación.

Un desafío central fue la implementación del firmware utilizando el lenguaje **C** y el framework **ESP-IDF** **(Internet of Things Development Framework)** , lo que permitió profundizar en el desarrollo robusto y de bajo nivel para dispositivos IoT. Asimismo, se buscó gain experiencia en la integración hardware-software mediante el uso y control de actuadores como **LEDs** y una pantalla **LCD 16x2** para la interfaz de usuario, y sensores críticos como el MPU6050 (para detectar inclinación y vibraciones), junto con sensores de humedad del suelo y de lluvia. Esta integración fue esencial para crear un sistema embebido completo capaz de medir variables ambientales y alertar de manera autónoma sobre posibles riesgos.

### 📝 Justificación  
La elección del enfoque para este proyecto se sustenta en tres pilares fundamentales: la **accesibilidad**, la **formación técnica especializada** y la **eficacia práctica** para abordar un problema real de alta relevancia en la región.

1.  **Enfoque de Bajo Costo y Accesibilidad:** Se priorizó el uso de hardware asequible y ampliamente disponible, como la **ESP32** y sensores comunes, para demostrar que es posible desarrollar una solución tecnológica robusta sin una inversión prohibitiva. Esto garantiza que el prototipo no solo sea un ejercicio académico, sino un modelo potencialmente escalable y replicable por entidades gubernamentales o comunidades en zonas de alto riesgo, donde los recursos económicos son often limitados. La filosofía de "bajo costo" es crucial para la viabilidad y el impacto social a largo plazo de proyectos de IoT.

2.  **Valor como Herramienta de Aprendizaje en IoT:** Este proyecto se concibió como una plataforma integral de aprendizaje. El uso del framework **ESP-IDF** y el lenguaje **C** fue una decisión técnica deliberada para ir más allá de entornos de programación simplificados y obtener un control profundo sobre el hardware, la gestión de memoria y las comunicaciones inalámbricas, *skills* esenciales para el desarrollo profesional en el campo de los sistemas embebidos. La integración práctica de una variedad de componentes periféricos—desde el sensor **MPU6050** para medir inclinaciones hasta actuadores como **LEDs** y pantallas **LCD**—proporcionó una experiencia invaluable en el ciclo completo de desarrollo de un dispositivo IoT, desde la concepción hasta la implementación y el monitoreo.

3.  **Eficiencia y Prevención Proactiva:** Frente a las tradicionales metodologías de inspección visual reactiva, este enfoque propone un sistema de monitoreo **continuo, autónomo y en tiempo real**. La capacidad de medir variables críticas (como vibraciones, humedad del terreno y precipitación) de forma simultánea y procesarlas localmente en la **ESP32** permite una respuesta inmediata ante signos de alerta temprana. Esta eficiencia en la detección puede marcar la diferencia entre una evacuación preventiva y una tragedia humana, transformando la gestión del riesgo de un modelo reactivo a uno proactivo.


