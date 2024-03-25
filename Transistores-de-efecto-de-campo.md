# Control analógico de motor DC con MOSFET

Básicamente se trata de un control analógico en modo seguidor (Drenador común, DC), que permite controlar el voltaje de salida en función del voltaje de entrada mediante un divisor de tensión resistivo. Permite el control de motores u otras cargas entregando un voltaje variable. 

_Nota: Esta no es una forma ideal de controlar un motor debido al calor residual producido por el MOSFET. La conmutación digital de ancho de pulso variable es un método mucho más eficiente_. 

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20analogico%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ywkb2qas)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/zTVO5Rs1RG4?si=Af1lHlSbqRJYunWF)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/de633fea-dd18-4850-938b-40bccbc77549)

Montaje en protoboard:

![20240325_175705](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/01c7f1ad-e2b4-4a3d-83ed-0157596b24d8)

Listado de componentes:
- Motor DC
- Potenciómetro 100k
- Transistor MOSFET de canal N. Por ejemplo IRF620
- Diodo rectificador 1N4004 (Flyback) 

***
# Control digital (PWM) de motor DC con MOSFET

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

![20240325_175007](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/ceb9e458-1059-4dcf-b925-b976a62ef9d9)

Listado de componentes (En la protoboard aparecen diversos componentes, pero los utilizados para esta aplicación son los siguientes):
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

***
# Control de nivel de luz con MOSFET

Utilizamos dos pulsadores para aumentar o disminuir la carga de un condensador que establece un voltaje de puerta (Gate) en el MOSFET. De este modo el MOSFET permite aumentar o disminuir la intensidad de la bombilla. 

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Nivel%20luz%20con%20Mosfet%20%5BKicad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/ywp9a97d)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/ltoWLP9WB-M?feature=share)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/64b31700-88a3-4c4f-8185-591b6ee032ff)

Montaje en protoboard:

![20240325_174859](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/511ad4be-52b8-4789-8baf-03f153eaf884)

Listado de componentes:
- Bombilla 12v automovil
- Transistor MOSFET de canal N IRF520
- 2 pulsadores
- Resistencia 10k 
- Condensador electrolítico de 470uF, 16v



