# Annexos de los codigos

### Main.c 
Es donde la mayoria del codigo esta.

Maneja toda la lógica del código como la lectura de los sensores, análisis de los datos para calcular variables como vibraciones, y finalmente la toma de decisión de si se debe disparar una alerta en base a la información.

https://github.com/AndresVasped/signs_of_instability/blob/main/src/main.c
Commentarios Adentro


### plataforma.ini
Siendo que nosotros programamos con vscode tocaba usar a platamformio como metodo de poder interactuar con el esp 32

https://github.com/AndresVasped/signs_of_instability/blob/main/platformio.ini


### Diagrama del montaje

<img width="1507" height="562" alt="image" src="https://github.com/user-attachments/assets/12f11f85-7a61-449e-b467-4a3bfde51333" />


### Material de apoyo

* https://www.youtube.com/watch?v=H9e1Up7xHjc
* https://www.youtube.com/watch?v=4YFMLajqKGQ&t=183s
* https://www.youtube.com/watch?v=kTwxxt73UC8
* https://youtu.be/-6MIlEkKwqg?si=d6ezN_bLtWw4vla1
* https://youtu.be/TwFZ4BJUX5c?si=VN0Ha5uXfulrpeZB


# Autoevaluación del protocolo de pruebas.

Lo que encontramos con nuestras pruebas es que si bien nuestros sensores funcionan bien y actúan cuando especificamos, encontramos que es posible que debamos ser más precisos con los valores que estamos comparando, como por ejemplo la humedad en la tierra. En nuestras pruebas, encontramos que la humedad en la tierra normal es mucho más alta de lo que se esperaba inicialmente, por lo que en lugar de que el sensor envíe una advertencia para casos extremos, también enviaba advertencias cuando la tierra estaba en la humedad esperada, por lo que nos dimos cuenta de que si tuviéramos que implementar este sistema en un escenario de la vida real, necesitaríamos investigar más los parámetros que estamos probando para ver si están en circunstancias normales para poder predecir con precisión cuándo ocurre algo fuera de lo común.