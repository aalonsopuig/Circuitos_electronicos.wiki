# Sistema combinacional

Utilizamos en este caso los simuladores [Logic Circuit](https://www.logiccircuit.org/) y [CircuitVerse](https://circuitverse.org/) para generar la tabla de la verdad de un circuito combinacional realizado exclusivamente con puertas NAND.

* [Ficheros de Logic Circuit](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Circuito%20combinacional%20%5BLogic%20Circuit%5D)
* [Versión CircuitVerse online](https://circuitverse.org/users/216209/projects/untitled-f5aa97e0-b14a-407d-b781-4c1d9d728fa2)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/6aedf29c-3835-4cc3-9bf8-67de10454aa3)

***
# Puertas lógicas basadas en NAND

Es posible generar cualquier puerta lógica mediante una combinación de puertas NAND. 

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/63462d73-b406-498e-a216-34f5f2051af4)

La siguiente simulación muestra un circuito en el que se ha utilizado un integrado SN7400 (cuádruple NAND de dos entradas TTL) para generar tres puertas: AND, NOT y NAND.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/3e5191c2-e158-45e3-ab0c-7d74575390f6)

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Puertas%20NAND%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/26obaeye)

Vídeo explicativo del circuito: <br><br>
[![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/c2d2a1ea-1b96-490e-89f3-1d8d4417a92c)](https://www.youtube.com/watch?v=qiOHiWcKW8s)


* [Esquemático en Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Puertas%20NAND%20%5BKicad%5D). 

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/5940ce2b-7456-443f-9ce8-55fc3c50f506)


Circuito montado sobre protoboard:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/36b4ec31-ad17-4012-91ca-6ab1669b2005)

**Listado de componentes**:
- 2 pulsadores
- Cuádruple NAND SN7400
- 3 LED
- 2 resistencias pull-down 4k7
- 3 resistencias 330 ohm (para diodos)

***
# Segundero con 555

En esta simulación contamos con un 555 funcionando como un generador multivibrador astable, generando a su salida un pulso de 1Hz (un pulso por segundo), que puede verse en el led de más a la izquierda. Esta señal entra en un contador de décadas (7490) que va mostrando a su salida el valor binario del número de pulsos recibidos. Este valor se va incrementando con cada pulso recibido. Este valor binario de 4 bits alimenta un decodificador de 7 segmentos (7447) que es un integrado que convierte una entrada binaria de 4 bits en las señales necesarias para encender los leds de un display de 7 segmentos. Entre el display y el decodificador hay un array de resistencias para limitar la corriente que llega a los leds del display de 7 segmentos.

La simulación en Falstad es más lenta que la realidad, por lo que para ver que cambia cada segundo, deberás utilizar un valor de condensador electrolítico de 10uF mediante los controles deslizantes de la derecha.

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Segundero%20con%20555%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/28p7akxa)
* Video corto del prototipo montado [AQUÍ](https://youtube.com/shorts/4PbdVOvjB-w?si=tpEW2YmCCZ6x9L4K)
* Video corto sobre la simulación [AQUÍ](https://youtube.com/shorts/SaWGlSFjzu0?si=s8M-HXHY5uJeg7rE)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/5554778a-7bfd-49a5-a98e-8700d1160931)

Disponemos también del esquemático y PCB diseñado en Kicad con componentes de inserción y placa a dos caras de cobre.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/5f6be970-9bc8-4355-877f-13526a724834)

* Esquemático y PCB [KiCad] [AQUÍ](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Segundero%20con%20555%20%5BKicad%5D)

Montaje en protoboard:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/e9d3c362-5582-4286-b389-c100f10a4a86)

**Listado de componentes**:
- 5 LED
- 5 Resistencias 330Ω
- 2 Resistencias de 1KΩ
- Circuito integrado NE555 (Timer)
- Condensador electrolítico de 470µF
- Condensador de 10nF
- Circuito integrado 7490 (Contador de décadas)
- Circuito integrado7447 (Decodificador BCD 7 segmentos ánodo común)
- Array de 8 resistencias 330Ω
- Display de 7 segmentos de ánodo común


