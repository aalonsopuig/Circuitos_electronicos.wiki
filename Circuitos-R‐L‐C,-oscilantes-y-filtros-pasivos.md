# Circuito R-L-C

Simulación que muestra el desfase en voltaje de un circuito serie RLC ante una tensión alterna. <br>
- V(a,b) que es el voltaje de R1 está en fase, <br>
- V(b,c) que es el voltaje de L1 se adelanta 90 grados y <br>
- V(c), que es el voltaje de C1 se atrasa 90 grados.

![image](https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/15cd5a1b-963c-4252-a2b2-0031f767f1cf)
<br>

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RLC%20%5BLTSpice%5D)
* [Fichero Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RLC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ymg7v97l)


***
# Filtro RC paso bajo

Simulación del efecto en frecuencia de un filtro paso bajo, que permite pasar bajas frecuencias y atenúa altas frecuencias. En este caso disponemos de un filtro cuya frecuencia de corte es 15,915kHz, que es donde se produce una atenuación de 3dB. La gráfica azul muestra la relación en dB entre la señal de entrada y la de salida, mientras que la gráfica en azul clarito (punteado) muestra el desfase de la señal de salida respecto de la de entrada.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/216afefc-f759-4894-a58a-e9df3c822b3b)

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20bajo%20%5BLTSpice%5D)

Disponemos además de un vídeo explicativo:<br><br>
[![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/c2d2a1ea-1b96-490e-89f3-1d8d4417a92c)](https://www.youtube.com/watch?v=Kla_IE8XZGo)
<BR>

En la siguiente simulación mostramos una señal original sobre la que se suma una señal de ruido de alta frecuencia (modificable). Esta señal resultante (señal a filtrar) es la que pasamos por el filtro y podemos observar a su salida el efecto de filtrado.<BR>
* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20bajo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2yblrrqr)


* Video corto explicativo [AQUÍ](https://youtube.com/shorts/A4GTVALlKZU)
<BR>

![image](https://github.com/user-attachments/assets/ebb4ea8a-7686-41d6-9d31-a8b654247ea2)



***
# Filtro RL paso alto

Simulación del efecto en frecuencia de un filtro paso alto, que permite pasar altas frecuencias y atenúa bajas frecuencias. En este caso disponemos de un filtro cuya frecuencia de corte es 350Hz, que es donde se produce una atenuación de 3dB. En la simulación es posible variar la frecuencia del generador de señal senoidal para comparar la amplitud a la salida con la de entrada al variar la frecuencia de esta.


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RL%20paso%20alto%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cvps5ng)



![image](https://github.com/user-attachments/assets/f9376783-2ef8-4af0-a7bc-f6f0358436ce)



***
# Filtro RC paso banda

Simulación del efecto en frecuencia de un filtro RC paso banda, que permite pasar una banda entre dos frecuencias de corte y atenúa las frecuencias que están fuera de esta banda. Este filtro está formado por un filtro paso alto de 9,94kHz de frecuencia de corte en serie con un filtro paso bajo de 795,775KHz de frecuencia de corte. La gráfica azul muestra la relación en dB entre la señal de entrada y la de salida, mientras que la gráfica en azul clarito (punteado) muestra el desfase de la señal de salida respecto de la de entrada.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d25a52eb-c637-4495-a043-cf0ba1b61cee)

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20banda%20%5BLTSpice%5D)
* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20banda%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2c5gync7)

![image](https://github.com/user-attachments/assets/5f8756fb-9267-489a-95a3-45f7471f3c03)


***
# Oscilador paralelo LC
En este tipo de osciladores o circuitos resonantes ocurre que cuando la frecuencia del generador es la misma que la de resonancia, L y C se anulan, comportándose como si tuviesen una impedancia infinita (ideal).

La simulación siguiente permite alterar la frecuencia del generador así como el valor del condensador, viéndose en la gráfica de correinte que hay junto al generador que al acercarse a la frecuencia de resonancia, la corriente pasa a ser prácticamente nula, porque el circuito presenta una impedancia muy alta.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Oscilador%20LC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrbku3sq)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/09463eed-02fa-4552-b1ec-8e1d4307a5a5)
