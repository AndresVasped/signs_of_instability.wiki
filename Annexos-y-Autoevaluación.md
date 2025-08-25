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

what we found with our testing is that while our sensors do perform well and does act when we specified we found that we may need to be more precise with what values we are comparing to as for example the humidity in the earth we found that in our testing that the humidity in normal dirt is much higher then was initially expected so rather then the sensor sending a warning for extremem cases it was also sending warnings when the dirt was in the expected humidity so we realized that if we were to implement this system into a real life scenario we would need to do more investigation into the parameters that we are testing for are in normal circurmastances to be able to accuratly predict when something out of the ordinary takes place. 