# Carga y descarga condensador 

Simulación de carga y descarga de un condensador, con visualización de voltaje y corriente<br><br>
![image](https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/c52100f1-2a7b-4efb-939e-0836342b2530)

Un generador de onda cuadrada genera una onda de 1Hz, de modo que cada 500msg está on y carga el condensador y cada 500msg está off y lo descarga a través de la resistencia de 1K. El voltaje en el condensador (curva azul) va aumentando según se carga. A la vez la corriente (línea roja) es alta al principio (condensador descargado) y v disminuyendo según se carga el condensador. En la descarga es el comportamiento opuesto.

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BLTSpice%5D)
* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BKicad%5D)

A continuación tenemos otra simulación, en este caso con Falstad, en la que podemos variar los valores de frecuencia, capacitancia y resistencia.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/49ef172a-f262-48fe-ad7a-4cfd6039d470)


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20condensador%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2cz8btnb)

Disponemos así mismo de un vídeo explicativo del circuito: <br><br>
[![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/c2d2a1ea-1b96-490e-89f3-1d8d4417a92c)](https://www.youtube.com/watch?v=1dRxIJUViVQ)
***

# Comportamiento de un condensador de acoplo y desacoplo

Esta simulación muestra el comportamiento de un condensador de acoplo, en la que puede verse cómo elimina la componente continua (offset) de una señal. Así mismo se muestra el efecto en la señal con un condensador de desacoplo, en el que se permite el paso de la componente continua, pero se atenúa la componente alterna (en este caso una fuente de ruido).

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20acoplo%20desacoplo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/225uxlk6)

<p align="center">
  <img width="650" src="https://github.com/user-attachments/assets/1089ff5c-43c3-4917-ad8c-5d90cb477516">
</p>

***




# Comportamiento en frecuencia y fase de un condensador de acoplo 

Simulación de comportamiento en frecuencia y fase de condensador de acoplo, mostrando el efecto de filtro de paso alto (eliminando por tanto componente continua) y que el desfase entre la señal antes y después del condensador es variable en función de la frecuencia.<br><br>
![image](https://github.com/user-attachments/assets/b460a28b-68e7-4010-8c23-8249c8fc0ebe)
<br>
En las curvas de arriba se muestra el comportamiento en el dominio de la frecuencia entre 1Hz y 10KHz.<br> 
La línea verde muestra el efecto de filtro paso alto.<br>
La línea azul muestra la fase de la señal de entrada (Vin), que permanece constante.<br>
La línea morada muestra el desfase de la salida (Vout) respecto de la entrada (Vin), que como puede verse varía con la frecuencia, de -90 a 0 grados
<br> 

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20en%20AC%20%5BKicad%5D)
