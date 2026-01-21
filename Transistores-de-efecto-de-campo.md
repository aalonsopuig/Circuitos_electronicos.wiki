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

La tensión aplicada a la compuerta del MOSFET se obtiene mediante un divisor de tensión resistivo, lo que permite variar de forma continua el nivel de control. Como resultado, la tensión presente en la salida sigue a la tensión de entrada, con la correspondiente caída asociada al MOSFET, permitiendo alimentar el motor con un voltaje ajustable. Se incorpora una resistencia de Pull-down de alto valor para descargar la puerta del MOSFET que tiene un efecto condensador.

Este tipo de configuración permite controlar la velocidad de motores DC u otras cargas variando la tensión aplicada, y resulta sencilla de implementar desde el punto de vista conceptual.

No obstante, este método no es eficiente, ya que el MOSFET disipa una potencia considerable en forma de calor al trabajar en región lineal. Por este motivo, el control mediante modulación por ancho de pulso (PWM) en conmutación es una solución mucho más eficiente y habitual en aplicaciones prácticas. 

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/614ecfb7-8a2a-4f64-8b35-1f1b8ed77446">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20analogico%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29mp286r)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/zTVO5Rs1RG4?si=Af1lHlSbqRJYunWF)



### Montaje en protoboard

<p align="center">
  <img width="450" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/f57a340f-4f73-46ce-b39c-b4f885eddaec">
</p>

**Listado de componentes**:
- Motor DC
- Potenciómetro 100k
- Transistor MOSFET de canal N. Por ejemplo IRF620
- Diodo rectificador 1N4004 (Flyback) 
<BR><BR>

## Control digital (PWM) de motor DC con MOSFET

El control por modulación por ancho de pulso (PWM, Pulse Width Modulation) es un método muy eficiente para regular la velocidad de un motor de corriente continua. Consiste en aplicar a la carga una señal digital que conmuta rápidamente entre encendido y apagado. Aunque la señal aplicada al motor es una señal pulsada entre 0 y VCC, el efecto mecánico y eléctrico es equivalente a aplicar una tensión continua cuyo valor medio depende del ciclo de trabajo (duty cycle) de la señal PWM.

Al variar el duty cycle, se modifica la energía media entregada al motor y, por tanto, su velocidad de giro. El MOSFET se utiliza como interruptor electrónico, trabajando alternadamente en corte y saturación, lo que reduce notablemente las pérdidas de potencia frente a un control analógico.

<p align="center">
  <img width="350" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/175a93b7-a345-407c-baa7-a80b6f10f357">
</p>
<BR><BR>

### Control PWM con MOSFET de nivel lógico

En esta primera simulación se emplea un MOSFET de canal N de nivel lógico, como por ejemplo un IRLZ44. Este tipo de MOSFET alcanza una conducción adecuada con tensiones de puerta del orden de 5 V, por lo que puede ser controlado directamente desde una señal TTL o desde un microcontrolador.

La puerta del MOSFET se excita mediante una señal cuadrada de 1 kHz con ciclo de trabajo ajustable. Se incluye una resistencia de pull-down de 1 MΩ para asegurar que la puerta se descarga cuando no hay señal de control, ya que eléctricamente se comporta como un condensador. El terminal source se conecta a masa y el drenador alimenta el motor, que dispone de un diodo de flyback para proteger el MOSFET frente a las sobretensiones generadas por la carga inductiva. El motor se alimenta desde una fuente de 15 V.

En esta configuración, la relación entre el duty cycle de la señal PWM y la velocidad del motor es directa: a mayor duty cycle, mayor velocidad.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/cf70b209-e498-4984-ac94-065d28e4f42c">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20digital%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ypue47mr)
* Simulación en Tinkercad (solo señal cuadrada) [AQUÍ](https://www.tinkercad.com/things/8a3EgrR2RD5-motor-mosfet-genfunc)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/0Sku0t10E3w?si=o-RU6JvksrK4FwBm)

Montaje en protoboard (Tinkedcad):

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/a7b7e9d5-6bf3-47d6-a42b-a806e7533bcd">
</p>
<BR><BR>

### Control PWM con MOSFET convencional (no lógico)

En la segunda simulación se utiliza un MOSFET de canal N que no es de nivel lógico, como un BS170 o un IRF620. Estos dispositivos requieren tensiones de puerta superiores a 5 V para entrar plenamente en conducción, por lo que no pueden ser controlados directamente desde una señal TTL.

Para resolver este problema se intercala un transistor bipolar NPN que actúa como adaptador de nivel, elevando la tensión aplicada a la puerta del MOSFET. En esta configuración, el transistor NPN invierte la señal de control, de modo que un duty cycle bajo en la entrada produce un duty cycle alto efectivo en el motor, y viceversa. Como resultado, la relación entre duty cycle y velocidad del motor queda invertida.

Si se desea recuperar una relación directa entre el duty cycle y la velocidad del motor, pueden utilizarse varias soluciones: añadir un segundo transistor NPN en cascada para volver a invertir la señal, o emplear un MOSFET de canal P en la etapa de potencia. En la práctica, la solución más habitual y sencilla es utilizar directamente un MOSFET de nivel lógico cuando el control se realiza desde señales de 5 V.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/3bdfdf11-054d-40c2-9379-f99048dd1dcb">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Control%20digital%20motor%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yvv7tufz)
<BR><BR>

## Control de nivel de luz con MOSFET

Esta simulación muestra un control sencillo de la intensidad luminosa de una bombilla utilizando un MOSFET de canal N como elemento de regulación.

La bombilla se conecta entre la alimentación y el drenador del MOSFET, empleando una configuración de conmutación por el lado bajo (low-side). Esta es la forma más habitual y eficiente de utilizar un MOSFET de canal N, ya que permite referenciar la compuerta a masa y asegurar una conducción adecuada del dispositivo sin necesidad de circuitería adicional.

El circuito emplea dos pulsadores que permiten aumentar o disminuir la carga de un condensador. La tensión almacenada en este condensador se aplica a la puerta (Gate) del MOSFET y determina su nivel de conducción. Al variar la tensión de puerta, el MOSFET modifica la corriente que circula por la bombilla, ajustando así su intensidad luminosa.

La compuerta del MOSFET presenta una impedancia de entrada muy elevada, por lo que prácticamente no consume corriente. Esto permite que el condensador mantenga su carga durante largos periodos de tiempo, actuando como un elemento de memoria que conserva el nivel de iluminación seleccionado entre pulsaciones.

El tiempo durante el cual se mantiene pulsado cada botón está directamente relacionado con el tiempo de carga o descarga del condensador y, por tanto, con el nivel de tensión alcanzado en la compuerta del MOSFET. Como consecuencia, el nivel luminoso final depende tanto del sentido como de la duración de la pulsación.

Aunque se trata de una solución sencilla y didáctica, el MOSFET trabaja en región lineal y disipa potencia en forma de calor. En aplicaciones prácticas de mayor potencia, el control mediante modulación por ancho de pulso (PWM) resulta mucho más eficiente. No obstante, este circuito es especialmente útil para comprender el control analógico de cargas mediante transistores de efecto de campo.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/5eabd733-1a92-400f-bb88-021af54cc879">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Nivel%20luz%20con%20Mosfet%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/25npols5)
* Video corto mostrando un circuito en funcionamiento [AQUÍ](https://youtube.com/shorts/ltoWLP9WB-M?feature=share)


### Montaje en protoboard

<p align="center">
  <img width="450" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/511ad4be-52b8-4789-8baf-03f153eaf884">
</p>

**Listado de componentes**:
- Bombilla 12v automovil
- Transistor MOSFET de canal N IRF520
- 2 pulsadores
- Resistencia 10k 
- Condensador electrolítico de 470uF, 16v



