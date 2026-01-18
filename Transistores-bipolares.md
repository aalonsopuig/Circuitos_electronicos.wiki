Un transistor bipolar es un dispositivo semiconductor de tres terminales capaz de controlar una corriente elevada mediante una corriente mucho menor. Gracias a este principio, los transistores bipolares se utilizan tanto como amplificadores de señal como interruptores electrónicos, constituyendo uno de los elementos fundamentales de la electrónica analógica y de potencia.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Transistor bipolar como conmutador

Esta simulación muestra el uso de un transistor bipolar como conmutador, tanto en configuración NPN como en configuración PNP, observando la transición entre los estados de corte y saturación.

Cuando la señal de entrada no polariza adecuadamente la unión base-emisor, el transistor permanece en corte y no conduce, por lo que la carga no recibe corriente. Cuando la señal de entrada supera el umbral de conducción, el transistor entra en conducción y puede saturarse, actuando como un interruptor cerrado.

En ambos montajes, la señal de salida queda invertida respecto a la señal de entrada, ya que el transistor conmuta la carga desde el lado alto o el lado bajo del circuito según la configuración elegida.

La simulación permite variar la tensión máxima de los pulsos de entrada para ver cómo afecta al paso entre corte, conducción y saturación en transistores NPN y PNP.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/dd2d8f6e-30d1-4fdb-bc64-4115821ad360">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20como%20conmutador%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2xk7chtj)
* Vídeo explicativo [AQUÍ](https://youtu.be/EqQOYnDLu1M)
<BR><BR>

## Relé con transistor y diodo de flyback

Un relé es un dispositivo electromecánico que permite controlar una carga eléctrica mediante el accionamiento de un electroimán. Este electroimán está formado por una bobina que, al ser alimentada, genera un campo magnético capaz de mover un conjunto de contactos mecánicos.

Esta simulación muestra el funcionamiento de un relé accionado mediante un transistor, una configuración habitual cuando se controla una carga inductiva desde una señal digital, como la procedente de un microcontrolador.

El interruptor simula la señal de control que activa o desactiva el transistor, permitiendo el paso de corriente por el bobinado del relé. Cuando el transistor conduce, el relé se energiza y conmuta sus contactos. Al cortar la conducción, el bobinado del relé tiende a mantener la corriente, generando una sobretensión elevada.

El diodo de flyback proporciona un camino de circulación para esa corriente en el momento del corte, limitando la sobretensión generada por la bobina y protegiendo al transistor de posibles daños. La simulación permite visualizar la importancia del diodo de protección en circuitos que incorporan cargas inductivas.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/15359e29-7547-4765-bbe4-ac9488837d92">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rele%20con%20transistor%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2yctekme)
* Short de vídeo explicativo [AQUÍ](https://youtube.com/shorts/NVGFrNJNJF4?si=u71XH7yapiSMj_4W)
<BR><BR>

## Transistor bipolar como seguidor de tensión

Esta simulación muestra el comportamiento de un transistor bipolar en configuración de seguidor de tensión, tanto con transistor NPN como con transistor PNP.

En esta configuración, la tensión de salida sigue a la tensión de entrada, manteniendo prácticamente la misma forma, pero desplazada aproximadamente una caída base-emisor del transistor. En el caso de un transistor NPN, la tensión de salida es ligeramente inferior a la de entrada, mientras que en el caso de un transistor PNP la relación es equivalente con la polaridad correspondiente.

El simulador permite variar la tensión de entrada y observar cómo la tensión de salida se adapta a ella, evidenciando que el transistor no amplifica tensión, sino que actúa como un adaptador de impedancias capaz de suministrar más corriente a la carga.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/8a1715ad-c0f9-4189-8385-50200cde962d">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20como%20seguidor%20de%20tensi%C3%B3n%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28ph7nf9)
<BR><BR>

## Transistor bipolar para adaptación de niveles lógicos

Esta simulación muestra cómo utilizar un transistor bipolar NPN para adaptar niveles lógicos entre circuitos que operan a distintas tensiones, en este caso entre 3,3 V y 5 V, permitiendo la comunicación bidireccional.

El circuito aprovecha el comportamiento del transistor como elemento de conmutación y su capacidad para conducir corriente en uno u otro sentido según el estado de las señales. De este modo, una señal lógica procedente de un circuito a 3,3 V puede accionar correctamente un circuito a 5 V, y viceversa, sin someter a ninguno de los dos a tensiones fuera de su rango de funcionamiento.

La simulación permite observar cómo los niveles lógicos se traducen de un dominio de tensión al otro manteniendo la integridad de la señal, lo que resulta especialmente útil en la interconexión de microcontroladores y dispositivos digitales con distintas tensiones de alimentación.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/d87d46d0-0baf-4dac-9474-bcf38bf91a08">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20como%20adaptador%20de%20niveles%20logicos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/295achd2)
<BR><BR>

## Transistor bipolar en sus tres modos de configuración: EC, BC y CC

Esta simulación muestra un transistor bipolar NPN conectado en sus tres configuraciones clásicas: emisor común (EC), base común (BC) y colector común (CC), permitiendo comparar su comportamiento y sus aplicaciones más habituales.

En la configuración de emisor común (EC), el emisor se utiliza como referencia común para la entrada y la salida. Es la configuración más empleada, ya que proporciona amplificación de corriente y de tensión, además de una inversión de fase entre la señal de entrada y la de salida.

En la configuración de base común (BC), la base es el punto común entre entrada y salida. Esta configuración no invierte la señal y presenta una ganancia de tensión elevada, pero una ganancia de corriente cercana a la unidad. Se utiliza principalmente en aplicaciones de alta frecuencia debido a su buen comportamiento dinámico.

En la configuración de colector común (CC), también conocida como seguidor de emisor, el colector es el nodo común. En este caso no existe amplificación de tensión, pero sí una elevada ganancia de corriente y una baja impedancia de salida, lo que la hace adecuada para adaptación de impedancias.

La simulación permite observar las diferencias de ganancia, fase e impedancia entre las tres configuraciones y comprender por qué cada una se utiliza en aplicaciones distintas.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/4bd5c967-1ada-4ef7-b0d3-5f403d740a4a">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20tres%20modos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cu8prsm)
<BR><BR>

## Amplificador con transistor bipolar en emisor común

El amplificador con transistor bipolar en configuración de emisor común es uno de los circuitos clásicos de la electrónica analógica básica y constituye un ejemplo fundamental para entender cómo un transistor puede amplificar señales de pequeña amplitud.

En esta configuración, el transistor se polariza de forma que trabaje en su región activa, permitiendo que pequeñas variaciones de tensión en la base produzcan variaciones mayores de tensión en el colector. El circuito proporciona amplificación de tensión y de corriente, e introduce una inversión de fase entre la señal de entrada y la de salida.

El uso de condensadores de acoplo permite aislar las componentes de continua entre las distintas etapas del circuito, mientras que la red de resistencias fija el punto de trabajo del transistor, asegurando un funcionamiento estable. La resistencia de emisor contribuye a la estabilidad térmica y al control de la ganancia, y puede estar parcialmente desacoplada en alterna mediante un condensador.

En este ejemplo se dispone de la simulación del circuito, del montaje real sobre protoboard y del diseño completo del PCB, lo que permite recorrer todo el proceso habitual de diseño electrónico: análisis teórico, simulación, implementación práctica y fabricación de una placa de circuito impreso.

Este tipo de amplificador se utiliza como etapa de entrada o preamplificación en numerosos sistemas electrónicos, especialmente cuando se trabaja con señales de bajo nivel procedentes de sensores o fuentes analógicas.

<p align="center">
  <img width="500" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/3513ada0-4ccf-40d6-9495-117bb7a7d4f3">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Amplificador%20con%20transistor%20bipolar%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2a3jg3m7)
* Video explicativo [AQUÍ](https://youtu.be/Zix5Zpu6YnE)

### Montaje en protoboard

<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/ffbe7200-c3d9-41d3-bf33-90555ab9caf1">
</p>


### Listado de componentes

- Transistor bipolar NPN BC547 o similar
- 2 Condensador 100nF
- Condensador electrolítico 1uF
- Resistencia 1.5k
- Resistencia 220 ohm
- Resistencia 10 ohm
- Resistencia 100 ohm
<br>

### Diseño de PCB

En este caso hemos realizado el diseño del PCB con KiCad. 
<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/aae3d7c8-8177-4946-8363-0d7146babd8a">
</p>

Puedes acceder a todos los ficheros del proyecto (Esquemático, PCB, BOM, Gerbers) [AQUÍ](https://github.com/aalonsopuig/KiCad_Ejemplos/tree/main/Amplificador%20de%20baja%20se%C3%B1al)<br>
<BR><BR>

## Tester de transistor bipolar en emisor común

Esta simulación actúa como un banco de pruebas altamente configurable para el estudio del transistor bipolar NPN en configuración de emisor común. Su objetivo no es mostrar un único circuito, sino permitir la exploración sistemática del comportamiento del transistor bajo distintas condiciones de polarización, excitación y carga.
<BR><BR>

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/bc3d23c3-1007-401a-9a1b-3069cfa88824">
</p>

El elemento central de la simulación es un transistor NPN, alrededor del cual se pueden configurar múltiples bloques funcionales. En la entrada pueden seleccionarse distintas fuentes de señal: una fuente de corriente configurable, una señal senoidal de frecuencia ajustable, un barrido senoidal en frecuencia y una señal cuadrada de 1,4 kHz y 5 V. Las señales senoidal y de barrido se acoplan a través de un condensador Cin configurable, mientras que las otras fuentes se inyectan directamente.

La polarización del transistor se realiza mediante un divisor resistivo Rb1/Rb2, cuyo valor de Rb2 es ajustable. Este divisor puede activarse o desconectarse, lo que permite comparar situaciones de amplificación en región activa con aplicaciones de conmutación en corte y saturación. Antes de la base se incluye una resistencia Rin configurable, que permite simular desde entradas de baja impedancia hasta condiciones típicas de conmutación.

En el colector, mediante un conmutador, puede seleccionarse una carga resistiva Rc alimentada por una fuente de tensión ajustable, o bien una carga inductiva formada por la bobina de un relé con su correspondiente diodo de flyback. En este último caso, el relé permite accionar una carga de ejemplo, ilustrando el uso del transistor como elemento de conmutación para cargas inductivas.

El emisor se conecta a masa a través de una resistencia Re configurable, en paralelo con un condensador de 1 µF, lo que permite estudiar el efecto de la realimentación en continua y el desacoplo en alterna.

La simulación ofrece múltiples puntos de salida: señal en el emisor con carga de alta impedancia, señal en el colector con carga de alta impedancia y señal en el colector acoplada mediante un condensador Cout configurable. Esto permite observar directamente el comportamiento del circuito en continua y en alterna.

Se incluyen medidas instantáneas de tensiones y corrientes en los terminales del transistor (Vbe, Vce, Vcb, Ib, Ic, Ie), así como gráficas en el dominio del tiempo. Además, se muestran aproximaciones a las curvas características de entrada (Vb/Ib) y de salida (Vc/Ic), lo que permite visualizar la recta de carga y el punto de funcionamiento Q.

Como complemento didáctico, la simulación incorpora un “tester” de transistor integrado que, mediante indicadores visuales, muestra si el transistor se encuentra en corte, en región activa o en saturación, proporcionando una referencia inmediata del estado de funcionamiento.

Con este entorno pueden estudiarse amplificadores en emisor común, circuitos de conmutación, seguidores de tensión y otros comportamientos derivados, convirtiendo la simulación en una herramienta especialmente útil para comprender de forma global el funcionamiento de los transistores bipolares en aplicaciones reales.

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20modo%20comun%20tester%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/25hkowmo)
* Vídeo explicativo [AQUÍ](https://www.youtube.com/watch?v=Us1msHZIksM)
<BR><BR>

## Interruptor crepuscular basado en transistor NPN

Interruptor crepuscular con transistor NPN. cuando la luz baja, el divisor de tensión entrega más de 700mV a la base del transistor y lo polariza, permitiendo la activación del relé. Con el relé podríamos activar una lámpara grande.

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Interruptor%20crepuscular_bjt_rele%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29slk77c)
* Vídeo explicativo corto [AQUÍ](https://youtube.com/shorts/VPzUTacD5W8?feature=share)

<p align="center">
  <img width="640" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/58366c6b-e237-4394-a064-7e1230ce698c">
</p>


**Montaje en protoboard**:

<p align="center">
  <img width="500" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/06a6e48a-0cce-4f11-8452-5acc51d890a2">
</p>


**Listado de componentes**:
- Relé
- Potenciómetro 100k
- Fotorresistencia
- Resistencia 1k
- Transistor bipolar NPN BC547 o similar
- Diodo rectificador 1N4004
- Bombilla (o bien LED + Resistencia 1k para demostrador)

<BR><BR>

## Alternancia de leds con dos transistores BJT

Esta simulación muestra un circuito que utiliza un divisor de voltaje o un pulso TTL (dependiendo de la posición del switch) para manejar dos LEDs (L1 y L2) a través de dos transistores BJT (Q1 y Q2). Dependiendo del nivel de voltaje en el punto A, que es ajustado por el divisor de voltaje (o el pulso TTL), el transistor Q1 puede activarse (saturación) o desactivarse (corte). Si Q1 se activa, el LED L1 se enciende. Simultáneamente, Q2 tendrá un comportamiento inverso a Q1, desactivándose (corte) cuando Q1 está activado (saturación) y viceversa. Esto hace que L2 se encienda solo cuando Q1 está desactivado (corte) y Q1 activado (saturación). El sistema podría ser utilizado para indicar si una señal está por encima o por debajo de un umbral determinado.


* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20Leds%20alternos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2a7ga3tt)

<p align="center">
  <img width="640" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/95d663e1-c0a9-4e28-83b3-8690fd8e3fe5">
</p>


