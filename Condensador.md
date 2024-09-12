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


# Condensador en AC 

Simulación de comportamiento de condensador con señal AC en frecuencia, mostrando el efecto de filtro de paso bajo en amplitud y el desfase en función de la frecuencia, mostrándose que el desfase entre corriente y voltaje es siempre de 90 grados (circuito ideal), pero el desfase entre la señal antes y después del condensador tiene un desfase variable en función de la frecuencia.<br><br>
![image](https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/c2e3f34d-ab4a-4dcc-a87b-13c90b5c961f)

En las curvas de la derecha se muestra el comportamiento en el dominio de la frecuencia entre 1Hz y 10KHz.<br> 
Las líneas azules se refieren al voltaje y las rojas a la corriente del condensador.<br> 
La azul más intensa muestra cómo la amplitud disminuye a medida que aumenta la frecuencia (menor reactancia capacitiva y por tanto menor impedancia), mostrando que estamos ante un filtro pasivo paso bajo, llegando a -36dBV en 10kHz.<br> 
La curva azul más clara formada por puntos indica el desfase respecto de la fuente, mostrando que a medida que la frecuencia aumenta, se empieza a producir un mayor desfase entre la señal de la fuente y la señal en los terminales del condensador, llegando a 90 grados de retraso respecto de la fuente.<br> 
Por otra parte las líneas rojas se refieren a la corriente, de modo que la roja de puntos (más clara) se refiere al desfase de la señal. Como puede verse, también se produce un aumento del desfase con la frecuencia, manteniéndose ambos desfases paralelos en todas las frecuencias, lo que muestra que la corriente queda desfasada respecto de la tensión 90 grados en toda frecuencia.

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20en%20AC%20%5BLTSpice%5D)
* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20en%20AC%20%5BKicad%5D)
