Los circuitos R-L-C combinan resistencias, bobinas y condensadores para dar lugar a comportamientos eléctricos dependientes de la frecuencia y del régimen de funcionamiento. A partir de estas combinaciones surgen fenómenos como la resonancia, la selección de frecuencia y el filtrado pasivo, que constituyen la base de numerosos sistemas electrónicos, desde circuitos de señal y audio hasta aplicaciones de radiofrecuencia y potencia.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Circuito R-L-C

Esta simulación muestra el comportamiento de un circuito RLC en serie alimentado por una fuente de tensión alterna, poniendo de manifiesto el desfase entre las tensiones en cada uno de sus elementos.

La tensión en la resistencia R1, V(a,b), se encuentra en fase con la corriente del circuito. La tensión en la bobina L1, V(b,c), se adelanta 90° respecto a la corriente, reflejando el comportamiento inductivo. Por su parte, la tensión en el condensador C1, V(c), se retrasa 90° respecto a la corriente, mostrando el comportamiento característico de los elementos capacitivos.

La simulación permite visualizar cómo, aun circulando la misma corriente por todos los elementos al estar conectados en serie, las tensiones presentan distintos desfases en función de la naturaleza resistiva, inductiva o capacitiva de cada componente.
<br><br>

<p align="center">
  <img width="900" src="https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/15cd5a1b-963c-4252-a2b2-0031f767f1cf">
</p>


* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RLC%20%5BLTSpice%5D)
* [Fichero Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RLC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ymg7v97l)

<BR><BR>

## Oscilador paralelo LC
Un circuito LC en paralelo presenta un comportamiento resonante en el que, para una frecuencia concreta llamada frecuencia de resonancia, los efectos inductivos y capacitivos se compensan entre sí. En condiciones ideales, el conjunto se comporta como si tuviera una impedancia muy elevada.

En esta simulación se muestra un circuito LC en paralelo alimentado por un generador de señal. Es posible modificar tanto la frecuencia del generador como el valor del condensador, lo que permite desplazar la frecuencia de resonancia del circuito.

La gráfica de corriente situada junto al generador permite observar que, al acercarse la frecuencia de la fuente a la frecuencia de resonancia, la corriente suministrada por el generador disminuye de forma significativa, llegando a ser prácticamente nula. Esto se debe a que, en resonancia, el circuito presenta una impedancia muy alta y apenas demanda corriente de la fuente.

La simulación facilita la comprensión del comportamiento resonante de los circuitos LC en paralelo y su uso como circuitos selectivos de frecuencia.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Oscilador%20LC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrbku3sq)

<p align="center">
  <img width="550" src="https://github.com/user-attachments/assets/6474981b-0ab9-4a61-a534-d9c67880887e">
</p>
<BR><BR>


## Filtro RC paso bajo: Filtrado de ruido de alta frecuencia

En esta simulación se muestra el uso de un filtro RC paso bajo para atenuar el ruido de alta frecuencia presente en una señal.

La señal de entrada está formada por una señal original a la que se le suma una señal de ruido externo de alta frecuencia, cuyo valor puede modificarse. Esta señal compuesta se aplica a la entrada del filtro y constituye la señal a filtrar.

A la salida del filtro puede observarse el efecto del filtrado, donde la componente de alta frecuencia se atenúa mientras se conserva la forma general de la señal original. El filtro utilizado presenta una frecuencia de corte de 15,915 kHz, a partir de la cual la atenuación del ruido se hace significativa.

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/63912fc0-f800-4df7-b34c-be268884ec8e">
</p>


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20bajo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/26bq5trr)
* Video corto explicativo [AQUÍ](https://youtube.com/shorts/A4GTVALlKZU)
<BR><BR>

## Filtro RC paso bajo: Comportamiento en frecuencia y fase

Esta simulación muestra el comportamiento en frecuencia de un filtro RC paso bajo, cuya función es permitir el paso de las bajas frecuencias y atenuar las altas frecuencias.

El filtro presentado tiene una frecuencia de corte de 15,915 kHz, punto en el que la señal de salida presenta una atenuación de 3 dB respecto a la señal de entrada. La gráfica en azul representa la ganancia del filtro en decibelios, mostrando la relación entre la amplitud de la señal de entrada y la de salida en función de la frecuencia.

La gráfica en azul claro, representada de forma punteada, muestra el desfase de la señal de salida respecto a la señal de entrada. Puede observarse cómo el desfase aumenta a medida que se incrementa la frecuencia, reflejando el comportamiento característico de los filtros paso bajo RC.
<br><br>

<p align="center">
  <img width="900" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/216afefc-f759-4894-a58a-e9df3c822b3b">
</p>

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20bajo%20%5BLTSpice%5D)
* Video explicativo [AQUÍ](https://www.youtube.com/watch?v=Kla_IE8XZGo)
<BR><BR>

## Filtro RC paso alto: Comportamiento en frecuencia y fase 

Esta simulación muestra la respuesta en frecuencia y en fase de un filtro paso alto RC, formado por una resistencia y un condensador en serie, con la salida tomada sobre la resistencia.
<br><br>

<p align="center">
  <img width="900" src="https://github.com/user-attachments/assets/b460a28b-68e7-4010-8c23-8249c8fc0ebe">
</p>

En la parte superior se representan las curvas en el dominio de la frecuencia para un barrido comprendido entre 1 Hz y 10 kHz. La curva de ganancia, representada en color verde, muestra el comportamiento típico de un filtro paso alto, en el que las bajas frecuencias se atenúan y las frecuencias altas se transmiten con una ganancia aproximadamente constante. Este comportamiento implica la eliminación de la componente continua de la señal.

La curva de fase de la señal de entrada (Vin), representada en color azul, permanece constante a lo largo de todo el barrido de frecuencia. La curva de fase de la señal de salida (Vout), representada en color morado, muestra el desfase introducido por el filtro. A bajas frecuencias, la salida presenta un desfase cercano a −90°, mientras que a altas frecuencias el desfase tiende a 0°. En la frecuencia de corte, el desfase toma un valor intermedio.

La simulación permite relacionar de forma visual el comportamiento en amplitud y fase del filtro con su estructura RC, sentando las bases para el estudio de filtros pasivos en el dominio de la frecuencia.
<br> 

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Condensador%20en%20AC%20%5BKicad%5D)
<BR><BR>

## Filtro RL paso alto

Simulación del efecto en frecuencia de un filtro paso alto, que permite pasar altas frecuencias y atenúa bajas frecuencias. En este caso disponemos de un filtro cuya frecuencia de corte es 350Hz, que es donde se produce una atenuación de 3dB. En la simulación es posible variar la frecuencia del generador de señal senoidal para comparar la amplitud a la salida con la de entrada al variar la frecuencia de esta.
<br><br>

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/fe821777-88d3-4405-b34f-3c768a70a674">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RL%20paso%20alto%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cvps5ng)
<BR><BR>

## Filtro RL paso bajo: Comportamiento en frecuencia y fase

Simulación de la respuesta en frecuencia de un filtro RL paso bajo formado por una bobina en serie y una resistencia conectada a masa. La tensión de salida se obtiene sobre la resistencia, por lo que las señales de baja frecuencia apenas se atenúan, mientras que las altas frecuencias son progresivamente rechazadas debido al aumento de la reactancia de la bobina.

En la simulación se utilizan los valores L = 100 mH y R = 1 kΩ, que proporcionan una frecuencia de corte aproximada de 1,6 kHz. La gráfica muestra la ganancia y el desplazamiento de fase entre señal de entrada y salida en función de la frecuencia. En la frecuencia de corte la atenuación es de 3 dB y el desfase alcanza aproximadamente −45°. A frecuencias muy superiores, la pendiente de atenuación es de −20 dB por década y el desfase tiende a −90°.

<br><br>

<p align="center">
  <img width="900" src="https://github.com/user-attachments/assets/9df55651-aaa2-4c05-9e1a-2d3d71e22095">
</p>

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RL%20desfases%20%5BKicad%5D).  

<BR><BR>

## Filtro RC paso banda

Esta simulación muestra el comportamiento en frecuencia de un filtro RC paso banda, que permite el paso de una banda de frecuencias comprendida entre dos frecuencias de corte y atenúa las frecuencias situadas fuera de dicha banda.

El filtro está formado por un filtro paso alto con una frecuencia de corte de 9,94 kHz conectado en serie con un filtro paso bajo cuya frecuencia de corte es de 795,775 kHz. De este modo, solo las frecuencias situadas entre ambos valores se transmiten con menor atenuación.

La gráfica en azul representa la ganancia del filtro en decibelios, mostrando la relación entre la amplitud de la señal de entrada y la de salida en función de la frecuencia. La gráfica en azul claro, representada de forma punteada, muestra el desfase de la señal de salida respecto a la señal de entrada.

La simulación permite visualizar simultáneamente el comportamiento en amplitud y en fase de un filtro paso banda RC.

<p align="center">
  <img width="900" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d25a52eb-c637-4495-a043-cf0ba1b61cee">
</p>

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20banda%20%5BLTSpice%5D)
<BR><BR>

En una simulación equivalente realizada con Falstad, el mismo filtro se analiza en el dominio del tiempo, aplicando a la entrada una señal cuyo contenido en frecuencia varía rápidamente. La comparación entre la señal de entrada y la de salida permite observar cómo el filtro atenúa las componentes fuera de la banda pasante

<p align="center">
  <img width="500" src="https://github.com/user-attachments/assets/f22d4aff-1730-407a-9819-322f29df26b7">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20banda%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2c5gync7)
<BR><BR>

Como complemento, se incluye una simulación realizada con KiCad, en la que se muestra el esquema eléctrico del filtro junto con su respuesta en frecuencia (diagrama de Bode). En ella pueden identificarse la frecuencia central \(f_0\), las frecuencias de corte \(f_1\) y \(f_2\), el ancho de banda (BW) y los puntos de corte correspondientes a una atenuación de 3 dB respecto al máximo de la banda pasante.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/da11dd6f-5f36-4b57-b3a0-5fe4b27e5186">
</p>

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20RC%20paso%20banda%20%5BKicad%5D). 
<BR><BR>


## Filtro RC rechazo banda Twin-T

Esta simulación muestra la respuesta en frecuencia de un filtro RC rechazo banda de doble T, también denominado filtro Twin-T. Su función es atenuar una banda estrecha de frecuencias alrededor de una frecuencia central f<sub>0</sub>, permitiendo el paso de las frecuencias situadas por debajo y por encima de dicha banda.

El circuito está formado por dos redes en forma de T conectadas en paralelo: una rama de comportamiento paso bajo y otra de comportamiento paso alto. Para obtener el rechazo, se mantienen las relaciones R, R, R/2 y C, C, 2C. En la frecuencia central, las señales procedentes de ambas ramas presentan amplitudes similares y fases opuestas, por lo que se cancelan en la salida.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/3f7ab450-827f-471e-9c9d-56a12baee173">
</p>

En este ejemplo se utilizan resistencias de 1,6 kΩ y 820 Ω, junto con condensadores de 100 nF y 220 nF, obteniéndose una frecuencia de rechazo próxima a 1 kHz. La gráfica permite identificar las frecuencias de corte inferior f<sub>1</sub> y superior f<sub>2</sub>, la frecuencia central f<sub>0</sub> y el ancho de banda:

BW = f<sub>2</sub> − f<sub>1</sub>

La profundidad del rechazo depende en gran medida de la precisión de las relaciones entre los componentes y de sus tolerancias.
<br><br>

<p align="center">
  <img width="900" src="https://github.com/user-attachments/assets/9a5f9f89-0332-445e-8a87-95b795e1e4d4">
</p>

* [Fichero versión KiCad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro_RC_rechazo_twinT_%5BKicad%5D).

<BR><BR>


## Circuito RC diferenciador

Simulación del funcionamiento de un circuito RC diferenciador, formado por un condensador en serie y una resistencia a masa. Cuando la constante de tiempo del circuito es mucho menor que el período de la señal de entrada, el condensador se carga y descarga casi por completo entre dos flancos consecutivos. Como resultado, la salida consiste en un impulso positivo en cada flanco de subida y otro negativo en cada flanco de bajada.

En esta simulación se aplica una señal cuadrada de 1 kHz a un circuito formado por un condensador de 1 nF y una resistencia de 10 kΩ, obteniéndose una constante de tiempo de 10 µs, equivalente aproximadamente a la centésima parte del período de la señal. Este tipo de circuitos se utiliza para la detección de flancos, la generación de pulsos de disparo y el acondicionamiento de señales digitales.
<br><br>

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/44dd181a-7ce9-4fbf-97e6-75621c6148d0">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RC_diferenciador_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://www.falstad.com/s.php?s=v5SQhp)
<BR><BR>

## Filtro RC: Conversión de una onda cuadrada en una señal casi senoidal

Simulación del funcionamiento de un filtro RC de tercer orden utilizado para reducir el contenido armónico de una onda cuadrada. Según el análisis de Fourier, una onda cuadrada puede descomponerse como la suma de una componente senoidal fundamental y una serie de armónicos impares (3f, 5f, 7f, ...), responsables de sus flancos abruptos.

En esta simulación la señal de entrada es una onda cuadrada de 10 kHz, por lo que su componente fundamental también es de 10 kHz, mientras que los primeros armónicos aparecen en 30 kHz, 50 kHz, 70 kHz, etc. El filtro está formado por tres redes RC conectadas en cascada, cada una con una resistencia de 1,5 kΩ y un condensador de 10 nF. A medida que la señal atraviesa cada etapa, los armónicos se atenúan mucho más que la componente fundamental, haciendo que esta pase a ser la componente predominante y que la señal de salida adquiera una forma muy próxima a una senoide.

La simulación muestra simultáneamente las señales de entrada y salida en el dominio temporal y sus respectivos espectros en frecuencia. También puede apreciarse el desfase introducido por el filtro y la reducción de la amplitud de la componente fundamental. Modificando el valor de las resistencias puede comprobarse el compromiso existente entre la eliminación de armónicos, la amplitud de salida y el desfase introducido por el filtro.
<br><br>

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/8404f493-8617-4924-b4a9-062cb7520a96">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RC_square_to_sin_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://www.falstad.com/s.php?s=MU4Piu).
<BR><BR>

Como complemento, la siguiente simulación en KiCad muestra la respuesta en frecuencia del mismo filtro. Puede observarse una pendiente de atenuación de aproximadamente 60 dB por década, característica de un filtro RC de tercer orden.

<p align="center">
  <img width="900" src="https://github.com/user-attachments/assets/b5db2d56-6beb-40a2-84f6-caa2fd3ee17e">
</p>

* [Fichero versión KiCad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RC_square_to_sin_%5BKiCad%5D)
<BR><BR>