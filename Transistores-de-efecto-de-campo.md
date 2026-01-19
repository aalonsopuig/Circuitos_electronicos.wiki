Un transistor de efecto de campo es un dispositivo semiconductor en el que la corriente que circula entre dos terminales se controla mediante un campo eléctrico aplicado a un tercer terminal. A diferencia de los transistores bipolares, los FET presentan una impedancia de entrada muy elevada y un control basado en tensión, lo que los hace especialmente adecuados para amplificación de señales, conmutación eficiente y aplicaciones que requieren bajo consumo en la etapa de control, desde circuitos de pequeña señal hasta electrónica de potencia.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## E-MOSFET de canal N como conmutador

Esta simulación muestra el funcionamiento de un MOSFET de enriquecimiento de canal N (e-MOSFET) utilizado como conmutador controlado por tensión.

La compuerta se excita mediante una señal cuadrada cuyo nivel alto (V Pulso) puede ajustarse para observar cómo influye en la conducción del MOSFET. El drenador está conectado a una fuente de alimentación Vcc (ajustable) a través de una resistencia de 10 kΩ, que actúa como resistencia de pull-up. La tensión de salida se toma en el drenador.

Cuando la tensión de compuerta es insuficiente, el MOSFET permanece en corte y la resistencia de pull-up eleva la salida hasta Vcc. Cuando la tensión de compuerta supera el umbral y el MOSFET conduce, el drenador se aproxima a masa, produciendo un nivel bajo en la salida. Por este motivo, la señal de salida en el drenador aparece invertida respecto a la señal aplicada a la compuerta.

La simulación permite comprobar el comportamiento de conmutación del MOSFET y la influencia del nivel de control y de Vcc en la salida.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/f1385b3a-347a-4107-8a60-e34a5a6a32b1">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Mosfet_conmutador%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2xk7chtj)
<BR><BR>

## MOSFET de canal N para adaptación de niveles lógicos

Esta simulación muestra el uso de un MOSFET de canal N como adaptador de niveles lógicos entre circuitos digitales que operan a distintas tensiones, por ejemplo entre 3,3 V y 5 V, permitiendo la comunicación bidireccional.

El circuito aprovecha la elevada impedancia de entrada de la compuerta y el comportamiento bidireccional del canal del MOSFET cuando conduce. De este modo, una señal lógica procedente de un dominio de 3,3 V puede comunicarse correctamente con un circuito a 5 V, y viceversa, sin forzar tensiones fuera del rango admisible por ninguno de los dispositivos.

La simulación permite observar cómo los niveles lógicos se traducen automáticamente entre ambos dominios de tensión manteniendo la integridad de la señal, lo que hace esta configuración especialmente adecuada para la interconexión de microcontroladores, sensores y periféricos digitales con diferentes tensiones de alimentación.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/47bcfab1-7687-4fb9-bcb2-1ca9b6cea4cd">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Mosfet_adaptacion_niveles%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24gsxd33)
<BR><BR>

## Control analógico de motor DC con MOSFET

Esta simulación muestra un control analógico de un motor de corriente continua utilizando un MOSFET de canal N en configuración de seguidor, también conocida como drenador común.

La tensión aplicada a la compuerta del MOSFET se obtiene mediante un divisor de tensión resistivo, lo que permite variar de forma continua el nivel de control. Como resultado, la tensión presente en la salida sigue a la tensión de entrada, con la correspondiente caída asociada al MOSFET, permitiendo alimentar el motor con un voltaje ajustable.

Este tipo de configuración permite controlar la velocidad de motores DC u otras cargas variando la tensión aplicada, y resulta sencilla de implementar desde el punto de vista conceptual.

No obstante, este método no es eficiente, ya que el MOSFET disipa una potencia considerable en forma de calor al trabajar en región lineal. Por este motivo, el control mediante modulación por ancho de pulso (PWM) en conmutación es una solución mucho más eficiente y habitual en aplicaciones prácticas. 

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/c479bd98-57ff-4fcc-b4aa-17408411e19d">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20analogico%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ywkb2qas)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/zTVO5Rs1RG4?si=Af1lHlSbqRJYunWF)



### Montaje en protoboard

<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/f57a340f-4f73-46ce-b39c-b4f885eddaec">
</p>

**Listado de componentes**:
- Motor DC
- Potenciómetro 100k
- Transistor MOSFET de canal N. Por ejemplo IRF620
- Diodo rectificador 1N4004 (Flyback) 
<BR><BR>

## Control digital (PWM) de motor DC con MOSFET

Al enviar una señal PWM (Pulse Width Modulation) entre 0 y 5V a la puerta del MOSFET, lo hacemos saltar entre los modos de corte y saturación, haciendo de interruptor. Esto hace que al motor le llegue una señal PWM entre 0 y VCC. El efecto que tiene en el motor es similar a si recibiese una tensión continua de valor igual al valor eficaz de la señal PWM recibida. Por ello se controla su velocidad en función del DutyCycle

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/175a93b7-a345-407c-baa7-a80b6f10f357)
<br><br>
**CON MOSFET LÓGICO**
<br><br>
Los MOSFET lógicos (ej IRLZ44) saturan con solo 5v en puerta (G). Por lo que se pueden alimentar directamente de una señal TTL (0..5v)

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20digital%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ypue47mr)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/0Sku0t10E3w?si=o-RU6JvksrK4FwBm)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/2aaefb30-37f7-4421-bf48-ba84676954c2)

Montaje en protoboard:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/ae8c70a8-6e61-4a46-9810-1dee010abaec)


**Listado de componentes** (En la protoboard aparecen diversos componentes, pero los utilizados para esta aplicación son los siguientes):
- Generador de PWM
- MOSFET lógico de canal N. IRLZ24N
- Motor DC
- Diodo rectificador 1N404

<br><br>
**SIN MOSFET LÓGICO**
<br><br>
En caso de usarse un MOSFET que no sea de nivel lógico (ej BS170, IFR620,...), deberá usarse un transistor para elevar el voltaje. En este ejemplo utilizamos uno tipo NPN y un MOSFET de canal N. El efecto es que para un PWM de duty mínimo se consigue máxima velocidad de motor y viceversa. Para conseguir un funcionamiento en el que velocidad y duty cycle estén alineados, utilizaríamos un MOSFET de canal P.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20digital%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yvv7tufz)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/8fb34493-f37e-4c34-a387-7a6648bfb19b)

<BR><BR>

## Control de nivel de luz con MOSFET

Utilizamos dos pulsadores para aumentar o disminuir la carga de un condensador que establece un voltaje de puerta (Gate) en el MOSFET. De este modo el MOSFET permite aumentar o disminuir la intensidad de la bombilla. 

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Nivel%20luz%20con%20Mosfet%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/ywp9a97d)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/ltoWLP9WB-M?feature=share)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/64b31700-88a3-4c4f-8185-591b6ee032ff)

Montaje en protoboard:

![20240325_174859](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/511ad4be-52b8-4789-8baf-03f153eaf884)

**Listado de componentes**:
- Bombilla 12v automovil
- Transistor MOSFET de canal N IRF520
- 2 pulsadores
- Resistencia 10k 
- Condensador electrolítico de 470uF, 16v



