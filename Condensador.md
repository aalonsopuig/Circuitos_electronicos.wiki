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

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20acoplo%20desacoplo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/225uxlk6)

<p align="center">
  <img width="550" src="https://github.com/user-attachments/assets/9afcc477-f37a-4bc7-9c89-63248da4b905">
</p>


## Filtro paso alto RC: comportamiento en frecuencia y fase 

Esta simulación muestra la respuesta en frecuencia y en fase de un filtro paso alto RC, formado por una resistencia y un condensador en serie, con la salida tomada sobre la resistencia.
<br><br>

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/b460a28b-68e7-4010-8c23-8249c8fc0ebe">
</p>

En la parte superior se representan las curvas en el dominio de la frecuencia para un barrido comprendido entre 1 Hz y 10 kHz. La curva de ganancia, representada en color verde, muestra el comportamiento típico de un filtro paso alto, en el que las bajas frecuencias se atenúan y las frecuencias altas se transmiten con una ganancia aproximadamente constante. Este comportamiento implica la eliminación de la componente continua de la señal.

La curva de fase de la señal de entrada (Vin), representada en color azul, permanece constante a lo largo de todo el barrido de frecuencia. La curva de fase de la señal de salida (Vout), representada en color morado, muestra el desfase introducido por el filtro. A bajas frecuencias, la salida presenta un desfase cercano a −90°, mientras que a altas frecuencias el desfase tiende a 0°. En la frecuencia de corte, el desfase toma un valor intermedio.

La simulación permite relacionar de forma visual el comportamiento en amplitud y fase del filtro con su estructura RC, sentando las bases para el estudio de filtros pasivos en el dominio de la frecuencia.
<br> 

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20en%20AC%20%5BKicad%5D)
