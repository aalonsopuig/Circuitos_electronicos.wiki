
La Electricidad es el conjunto de fenómenos físicos asociados al movimiento de cargas eléctricas, a través de un conductor. Este flujo de cargas genera corrientes eléctricas que pueden utilizarse para alimentar dispositivos, transmitir energía o realizar trabajos mecánicos. 
<BR><BR>
En esta página veremos algunas simulaciones que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Sentido real y sentido convencional de la corriente

En estos dos circuitos se muestra una fuente de corriente continua alimentando una bombilla, diferenciándose únicamente en el sentido en el que se representa la corriente.

<p align="center">
  <img width="400" alt="sentido de la corriente" src="https://github.com/user-attachments/assets/151ca6e1-af81-47b8-81ac-913be7cd1c0a">
</p>

El sentido real de la corriente corresponde al movimiento físico de los electrones, que se desplazan desde el terminal negativo de la fuente hacia el terminal positivo a través del circuito externo. Este es el comportamiento que ocurre a nivel microscópico en los conductores metálicos.

El sentido convencional de la corriente es una convención histórica que considera que la corriente circula desde el terminal positivo hacia el negativo de la fuente. Aunque no coincide con el movimiento real de los electrones, esta convención se adoptó antes de conocer la naturaleza del electrón y se mantiene por coherencia y simplicidad en el análisis de circuitos.

En la práctica, todas las leyes, esquemas, símbolos y hojas de datos utilizan el sentido convencional de la corriente, por lo que es el que se emplea de forma sistemática en electrónica, independientemente del tipo de portadores de carga que existan en el material.
<BR><BR>

## Pilas en serie y pilas en paralelo

Una pila real puede modelarse como una fuente de tensión ideal (fuerza electromotriz, FEM) en serie con una resistencia interna. 

Esta simulación permite analizar el comportamiento de varias pilas conectadas en serie y en paralelo utilizando un modelo realista, en el que cada pila se representa mediante una fuente de tensión con su correspondiente resistencia interna.

<p align="center">
  <img width="643" src="https://github.com/user-attachments/assets/6a12125e-5bdd-4a04-8403-40b51f3be00a">
</p>

En la conexión en serie, las tensiones de las pilas se suman, mientras que la resistencia interna equivalente también aumenta. Esta configuración se utiliza cuando se necesita una mayor tensión en bornas para alimentar una carga. La simulación permite observar cómo el incremento de tensión se traduce en un aumento de la corriente suministrada a la carga, siempre limitado por la resistencia total del circuito.

En la conexión en paralelo, la tensión en bornas se mantiene igual a la de una sola pila, pero la resistencia interna equivalente disminuye. Como consecuencia, el conjunto es capaz de suministrar una mayor corriente a la carga sin que la tensión caiga de forma significativa. Esta disposición se emplea cuando se requiere aumentar la capacidad de corriente o la autonomía del sistema.

Mediante la simulación puede compararse el valor de la tensión, la corriente y la caída de tensión en bornas en ambas configuraciones, ayudando a entender por qué las pilas se conectan en serie o en paralelo según las necesidades del circuito.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/167933dfcc4664db4ec4f445186678d20fc7c4dc/Circuitos/Pilas_serie_paralelo%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2ca24wzl)
<BR><BR>

## Corriente continua y resistencia interna de una batería

Una batería real puede modelarse como una fuente de tensión ideal (fuerza electromotriz, FEM) en serie con una resistencia interna. Este modelo permite entender por qué una misma batería puede suministrar corrientes extremadamente altas en unas condiciones y corrientes muy bajas en otras.

La simulación representa una batería de 12 V con una resistencia interna Ri ajustable. Se muestran dos medidas de tensión: la FEM de la batería y la tensión en bornas, que depende de la corriente suministrada y del valor de la resistencia interna.

<p align="center">
  <img width="871" src="https://github.com/user-attachments/assets/98467bc3-c4fb-42fc-8def-f9baf1633fd4">
</p>

Mediante un conmutador se puede elegir entre dos cargas conectadas a la batería. En una posición se conecta una resistencia muy baja (50 mΩ), que simula un pseudocortocircuito. En esta situación la corriente alcanza valores muy elevados, superiores a los cientos de amperios, y la tensión en bornas cae debido a la resistencia interna de la batería. Este caso ilustra lo que ocurre cuando se cortocircuita una batería de automóvil, como se muestra en el vídeo más abajo, donde una llave metálica llega a fundirse por el efecto térmico de la corriente.

En la otra posición del conmutador se conecta una resistencia de mayor valor, ajustable, que permite simular cargas como el cuerpo humano. En este caso la corriente se reduce a valores del orden de miliamperios, ya que la resistencia de la carga limita el paso de corriente, motivo por el cual al tocar los bornes de una batería de 12 V no se percibe ningún efecto.

La simulación permite además variar el valor de la resistencia interna Ri para observar cómo influye en la corriente suministrada y en la caída de tensión en bornas, mostrando de forma práctica la importancia de la resistencia interna en las fuentes reales de corriente continua.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Bateria%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cpcamyh)

* Video de cortocircuito de una batería [AQUÍ](https://youtu.be/LwfPaUd274E?si=XgyPzTgVMsXAVDFM)
<BR><BR>

## Estimación de la resistencia interna de una fuente

Una forma práctica de estimar la resistencia interna de una fuente de tensión consiste en medir su voltaje en vacío y comparar este valor con el voltaje y la corriente suministrados cuando se conecta una carga externa.

En el vídeo y en la simulación siguientes se mide primero la tensión en bornas de la fuente sin carga conectada, obteniendo el valor de tensión en vacío. A continuación se conecta una resistencia externa y se miden tanto la tensión en bornas como la corriente que circula por la carga.

La resistencia interna de la fuente puede estimarse a partir de la caída de tensión producida al conectar la carga y del valor de la corriente suministrada, mostrando de forma sencilla cómo una fuente real se desvía del comportamiento ideal.

<p align="center">
  <img width="535" src="https://github.com/user-attachments/assets/a7864651-fee5-4bf6-8d3f-53d8c1d0d2bf">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/838886fadb10b0da370f7a8a47c2825a1f77347c/Circuitos/Resistencia_interna_fuente%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2yucwaxe)

* Video corto explicativo [AQUÍ](https://youtube.com/shorts/i7pugMk6HAE)
<BR><BR>

## Comparación de señales continua y alterna en el dominio del tiempo

Esta simulación muestra de forma simultánea la evolución temporal de una señal de tensión continua y de una señal de tensión alterna senoidal, permitiendo comparar directamente ambas formas de onda en el dominio del tiempo.

La señal continua presenta un valor de tensión constante, mientras que la señal alterna varía periódicamente alrededor de un valor medio nulo. En la simulación es posible modificar el valor máximo de la señal alterna, su frecuencia y su fase, así como el valor de la tensión continua, para observar cómo cambian sus representaciones temporales y su relación entre sí.

La superposición de ambas gráficas facilita la comprensión de las diferencias fundamentales entre tensión continua y alterna y prepara el terreno para el análisis posterior de señales en el dominio de la frecuencia.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/440d517a722e8b784c04bacb2a56434fedfd236c/Circuitos/Alterna_vs_continua%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/252c3zrw)

<p align="center">
  <img width="475" src="https://github.com/user-attachments/assets/863090a8-c3bd-4e13-99b8-a48bced61322">
</p>

<BR><BR>

## Efecto de tensión alterna y continua en resistencia

La tensión eficaz de una señal alterna es el valor de tensión continua equivalente que produciría el mismo efecto eléctrico sobre una resistencia.

Esta simulación permite ver el comportamiento de la tensión alterna (AC) y continua (DC) aplicada a una resistencia (en este caso una hipotética plancha en la que no se considera efecto inductivo). La simulación permite variar la tensión máxima de ambas fuentes y conmutar entre una y otra. Puede observarse que cuando la tensión eficaz (Vrms) de la fuente alterna es igual a la tensión de la fuente continua, la resistencia consume la misma corriente (eficaz, Arms, o continua).

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Plancha%20AC%20DC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29bbofwt)

* Video corto explicativo [AQUÍ](https://youtube.com/shorts/BdIGFqT3g6A?si=x8MpiwcUTiCvFnso)

<p align="center">
  <img width="994" src="https://github.com/user-attachments/assets/1e8c69dc-1f7c-4da6-b3da-6339d568060d">
</p>
<BR><BR>

## Comportamiento de corriente alterna

Una señal alterna puede analizarse observando cómo varía en el tiempo o estudiando cómo se distribuye su contenido en frecuencia.

Esta simulación permite ver el comportamiento de una señal alterna senoidal en el dominio del tiempo y en el dominio de la frecuencia. Asimismo, permite ver sus valores de voltaje máximo, mínimo, eficaz (RMS) y medio. Es posible alterar el valor máximo de tensión (Vmax), la frecuencia y la fase de la fuente alterna para ver cómo afectan a las mediciones.

Dado que la fuente es senoidal pura, en el dominio de la frecuencia la señal aparece concentrada en un único pico correspondiente a su frecuencia fundamental.

* Video corto de explicación [AQUÍ](https://www.youtube.com/shorts/DAdyqQan3eo)
* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Fuente%20alterna%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24lep4kb)

<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/0f1f5809-c03c-4dda-b57f-d971c90f5f13">
</p>
<BR><BR>

## Representación fasorial de señales senoidales

Cuando se trabaja con señales senoidales de la misma frecuencia, resulta útil representarlas mediante fasores. Un fasor es un vector que gira a velocidad angular constante y cuya proyección sobre un eje representa el valor instantáneo de la señal en el dominio del tiempo.

En la animación se muestran varias señales senoidales con distinta amplitud y desfase, junto con sus fasores equivalentes. La longitud de cada fasor representa la amplitud de la señal, mientras que su ángulo indica su fase relativa respecto a una referencia común.

La representación fasorial permite visualizar de forma sencilla el desfase entre señales y simplifica el análisis de circuitos en régimen sinusoidal, ya que transforma la evolución temporal de las señales en relaciones geométricas entre vectores.

<p align="center">
  <img width="604" src="https://github.com/user-attachments/assets/08a09f7c-3eff-48a8-9220-257c0ef40245">
</p>

