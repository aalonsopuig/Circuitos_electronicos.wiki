Un condensador es un componente electrónico capaz de almacenar energía en forma de campo eléctrico entre dos conductores separados por un material aislante. Su comportamiento depende tanto de su capacidad como de la forma en que varía la tensión aplicada, por lo que juega un papel fundamental en circuitos de filtrado, acoplo, desacoplo y temporización, tanto en electrónica analógica como digital.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Carga y descarga condensador 

Esta simulación muestra el proceso de carga y descarga de un condensador a través de una resistencia, así como la evolución temporal de la tensión y de la corriente.

Un generador de onda cuadrada de 1 Hz alimenta el circuito, de modo que cada 500 ms la señal se encuentra en nivel alto y el condensador se carga, y durante los siguientes 500 ms la señal pasa a nivel bajo y el condensador se descarga a través de una resistencia de 1 kΩ.
<br><br>

<p align="center">
  <img width="800" src="https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/c52100f1-2a7b-4efb-939e-0836342b2530">
</p>

Durante la carga, la tensión en el condensador (curva azul) aumenta progresivamente, mientras que la corriente (línea roja) es máxima al inicio, cuando el condensador está descargado, y va disminuyendo a medida que se aproxima a su tensión final. Durante la descarga se observa el comportamiento inverso: la tensión desciende y la corriente cambia de sentido, disminuyendo en valor absoluto con el tiempo.

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BLTSpice%5D)
* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BKicad%5D)

A continuación tenemos otra simulación, en este caso con Falstad, en la que podemos variar los valores de frecuencia, capacitancia y resistencia.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/e65838d9-2e6e-4ec3-beb0-31e2b5b3e68d">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2cz8btnb)
* Video explicativo [AQUÍ](https://www.youtube.com/watch?v=1dRxIJUViVQ)
<BR><BR>


## Desfase entre corriente y tensión en un condensador

En el circuito RC en serie que se muestra en la simulación, la corriente es común a todos los elementos del circuito. La tensión en la resistencia está en fase con la corriente, mientras que en el condensador la tensión se retrasa respecto a la corriente en 90°, lo que refleja el comportamiento característico de los elementos capacitivos en corriente alterna.

Como consecuencia, aparece un desfase global entre la tensión de la fuente y la corriente del circuito, en el que la corriente adelanta a la tensión un ángulo que depende de la relación entre la resistencia y la reactancia capacitiva del condensador.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/35674947-0c7d-4943-b106-1fd09ad70952">
</p>


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RC%20desfases%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/27oadmsk)

Este comportamiento puede reproducirse en laboratorio conectando el circuito a un osciloscopio de doble canal. Es importante que la toma de masa de ambas sondas se conecte al mismo punto del circuito y que la señal de tensión correspondiente a la resistencia se configure invertida en el osciloscopio. De este modo se visualiza directamente el desfase entre las tensiones en la resistencia y en el condensador. Dado que la tensión en la resistencia está en fase con la corriente, puede deducirse a partir de esta medida el desfase entre la corriente y la tensión en el condensador.

<p align="center">
  <img width="300" src="https://github.com/user-attachments/assets/902a49f8-95c7-4ae4-9012-197c7da80ae8">
</p>


## Comportamiento de un condensador de acoplo y de desacoplo

Esta simulación muestra el comportamiento de un condensador de acoplo y de un condensador de desacoplo en un circuito.

En el caso del condensador de acoplo, puede observarse cómo se elimina la componente continua de una señal, permitiendo únicamente el paso de la componente alterna. Este tipo de configuración se utiliza habitualmente para aislar etapas de continua sin afectar a la señal útil.

Asimismo, se muestra el efecto de un condensador de desacoplo, que permite el paso de la componente continua hacia la carga mientras atenúa la componente alterna superpuesta, representada en este caso como una fuente de ruido. Este uso es habitual para estabilizar tensiones de alimentación y reducir perturbaciones no deseadas.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/9afcc477-f37a-4bc7-9c89-63248da4b905">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20acoplo%20desacoplo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/225uxlk6)
<BR><BR>

## Elevador de nivel con acoplo capacitivo y divisor de tensión

Esta simulación muestra una configuración habitual en la entrada de amplificadores, cuyo objetivo es desplazar una señal alterna alrededor de un nivel de tensión adecuado para la polarización de la etapa siguiente, manteniendo aislada la componente continua de la fuente de señal.

El circuito está formado por un condensador de acoplo seguido de un divisor de tensión resistivo (R1 y R2), que fija el nivel de continua de la señal de salida. De este modo, la señal de entrada se superpone a una tensión de referencia definida por el divisor, elevando su nivel medio sin modificar directamente la fuente original.

La simulación dispone de dos fuentes de entrada conmutables: una señal senoidal y una señal cuadrada, ambas con frecuencia ajustable. Esto permite comprobar que esta técnica es adecuada para señales senoidales o suavemente variables, pero no resulta apropiada para señales cuadradas, cuya forma se ve distorsionada debido al comportamiento de filtro paso alto introducido por el condensador de acoplo.

El valor del condensador de acoplo, así como los valores del divisor de tensión (R1 y R2), pueden ajustarse para observar su influencia en el desplazamiento de nivel y en la forma de la señal de salida. La carga conectada a la salida también es ajustable, permitiendo analizar el efecto de la impedancia de carga sobre el funcionamiento del circuito.

En el dominio del tiempo se muestran las señales de entrada y de salida, indicando sus valores máximos y mínimos. Esto permite visualizar claramente cómo el divisor de tensión fija el nivel medio de la señal de salida y cómo dicho nivel depende de los valores seleccionados.

Este tipo de configuración se utiliza de forma generalizada en la entrada de amplificadores para fijar el punto de polarización de transistores u amplificadores operacionales, siendo una solución sencilla, estable y predecible cuando se trabaja con señales alternas dentro de un rango de frecuencias determinado.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/c8f34466-77d1-4ded-8622-a9618f5cbf98">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Elevador_con_acoplo_capacitivo_y_divisor_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2db6spqm)



