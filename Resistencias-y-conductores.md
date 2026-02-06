Las resistencias son componentes electrónicos que se oponen al paso de la corriente eléctrica en un circuito. Se miden en ohmios (Ω) y se utilizan de forma sistemática para limitar la corriente, establecer niveles de tensión mediante divisores, polarizar componentes activos y proteger elementos sensibles frente a sobrecorrientes. Según su comportamiento, pueden clasificarse en resistencias fijas, variables y dependientes de otras magnitudes físicas.
<BR><BR>
En esta página veremos algunas simulaciones que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Ley de Ohm: relación tensión–corriente en una resistencia

La ley de Ohm establece que, en un conductor óhmico, la corriente que lo atraviesa es proporcional a la tensión aplicada entre sus extremos, siendo la constante de proporcionalidad la resistencia. Esta relación se expresa como V = I·R y describe un comportamiento lineal entre tensión y corriente.

En esta simulación se dispone de dos fuentes de alimentación: una fuente de tensión continua (DC) y una fuente de tensión alterna (AC), ambas con voltaje ajustable. Mediante un interruptor es posible seleccionar cuál de las dos fuentes se aplica a la resistencia de valor fijo.

En el caso de la fuente DC, al variar la tensión aplicada se obtiene una gráfica V/I que dibuja una recta en el cuadrante positivo, mostrando de forma directa la proporcionalidad entre tensión y corriente. En el caso de la fuente AC, la tensión y la corriente alternan de signo, recorriendo ambos cuadrantes de la gráfica, pero manteniendo en todo momento una relación lineal entre ambas magnitudes. De este modo se comprueba que la ley de Ohm se cumple tanto en continua como en alterna para una resistencia ideal. 

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Ley_Ohm%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/26ee2g3c)

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/b095cd5d-1027-49d9-97ce-a46e8518ed0c">
</p>

## Caída de tensión en resistencia

Esta simulación muestra cómo se mide la caída de tensión en una resistencia utilizando un voltímetro, o un multímetro configurado en modo de medición de voltaje.

El circuito está formado por una batería ideal de 30 V y dos resistencias conectadas en serie, de 25 kΩ y 5 kΩ. El voltímetro se conecta en paralelo con la resistencia de 5 kΩ para medir la tensión que cae en ella.

Se asume que el voltímetro tiene una impedancia muy alta, por lo que su conexión no altera el funcionamiento del circuito. La simulación permite comprobar que la caída de tensión en cada resistencia depende de su valor y de la corriente que circula por el circuito, de acuerdo con la ley de Ohm.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Caida%20de%20tensi%C3%B3n%20en%20resistencia%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2alrbszp)

<p align="center">
  <img width="350" src="https://github.com/user-attachments/assets/076019da-642e-457f-92e5-a2173b09b459">
</p>

## Divisor de tensión resistivo con y sin carga

Esta simulación muestra el funcionamiento de un divisor de tensión resistivo y el efecto que produce la conexión de una carga en su salida.

El circuito está formado por una fuente de tensión continua de 30 V y dos resistencias iguales de 10 kΩ conectadas en serie (R1 y R2). En ausencia de carga, la tensión de salida del divisor es de 15 V, valor que se mide mediante un voltímetro conectado a la salida.

Mediante un interruptor puede conectarse una resistencia de carga en la salida del divisor. Esta resistencia queda en paralelo con R2, reduciendo el valor de la resistencia equivalente de la rama inferior del divisor. Como consecuencia, al conectar la carga la tensión de salida disminuye respecto al valor ideal sin carga.

La simulación permite modificar el valor de la resistencia de carga para observar cómo su influencia depende de su magnitud y entender por qué los divisores de tensión solo funcionan correctamente cuando la carga tiene una resistencia mucho mayor que R2.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/c42eefe857ed39d36e31538052051d8f051f5f7d/Circuitos/Divisor_tension_con_sin_carga%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/23gzll5f)

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/b3712c57-516c-48ed-87c0-e13c0b6f65c0">
</p>

## Algoritmo evolutivo para cálculo de componentes de un divisor

El siguiente Jupyter notebook muestra un ejemplo educativo de algoritmos evolutivos en Python, aplicados al diseño de un divisor de tensión resistivo que debe alcanzar un valor de salida concreto sin superar un límite de corriente. El problema es sencillo y puede resolverse también mediante búsqueda exhaustiva, incluida en el propio notebook para comparar resultados.

El objetivo principal es ilustrar cómo funcionan los algoritmos evolutivos (representación de individuos, selección, cruce, mutación y elitismo) en un caso práctico del ámbito de la electrónica, usando resistencias de la serie E12.

El notebook contiene:
- Una implementación completa con algoritmos evolutivos.
- Una solución equivalente mediante fuerza bruta.
- Comparación de resultados entre ambos métodos.

Puede ejecutarse desde [Google Colab](https://colab.research.google.com/) o desde un IDE tipo [VsCode](https://code.visualstudio.com/).

* [Jupyter Notebook](https://github.com/aalonsopuig/InteligenciaArtificial/tree/eab2bce99db532bd31aee36c6897a4366dd7572e/Evolutivos_Divisor)
<BR><BR>

## Divisor de tensión con potenciómetro

Estas simulaciones muestran el uso de un potenciómetro como divisor de tensión para obtener un voltaje de salida ajustable.

En la siguiente simulación realizada con LTspice se utiliza un modelo de potenciómetro importado desde una librería externa. El cursor del potenciómetro se desplaza de forma automática (wip automático), simulando el cambio continuo de la posición del dial y permitiendo observar cómo varía la tensión de salida en función de dicha posición en una gráfica.

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Divisor%20de%20tensi%C3%B3n%20con%20potenci%C3%B3metro%20%5BLTSpice%5D)

<p align="center">
  <img width="850" src="https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/08e298e9-af9d-4b19-8c72-03388f9b1056">
</p>

En la siguiente simulación con Falstad, el potenciómetro se utiliza también como divisor de tensión, pero en este caso el ajuste se realiza de forma manual. Un voltímetro conectado a la salida permite visualizar directamente el valor de la tensión obtenida para cada posición del potenciómetro.

Ambas simulaciones ilustran cómo el potenciómetro permite seleccionar un nivel de tensión intermedio entre los terminales de alimentación de forma sencilla y controlada.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/4d6eb48c6e1b09f4609d7e1f5b51927972aa42ed/Circuitos/Divisor%20de%20tensi%C3%B3n%20con%20potenci%C3%B3metro%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2ywsjdzw)

<p align="center">
  <img width="350" src="https://github.com/user-attachments/assets/2968e7a9-d8fd-427f-a3ba-a8815203bfb9">
</p>

## Divisor de tensión con LDR

Esta simulación muestra dos divisores de tensión en los que una de las resistencias es una LDR, cuyo valor disminuye al aumentar el nivel de iluminación.

En el circuito de la izquierda, la LDR se encuentra en la parte inferior del divisor. En esta configuración, al aumentar la luz la resistencia de la LDR disminuye y la tensión de salida medida con el voltímetro se reduce.

En el circuito de la derecha, la LDR se sitúa en la parte superior del divisor. En este caso, al aumentar la iluminación la resistencia de la LDR disminuye y la tensión de salida aumenta.

Este tipo de configuración se utiliza de forma habitual para convertir variaciones de resistencia de sensores en variaciones de tensión, facilitando su lectura y procesamiento por circuitos electrónicos posteriores.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/768818313e2477aeb362a2b49170f7da3af7d4e5/Circuitos/Divisor%20de%20tensi%C3%B3n%20con%20LDR%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29tck26y)

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/b502db59-0afa-401c-adfd-ed25798317da">
</p>

## Puente de Wheatstone y medición de variaciones de resistencia

El puente de Wheatstone es un circuito clásico utilizado para convertir pequeñas variaciones de resistencia en una señal de tensión diferencial. Se emplea especialmente en aplicaciones que requieren buena inmunidad al ruido (mejor rechazo de interferencias comunes que un divisor de tensión simple) y la posibilidad de ajustar el punto de equilibrio del circuito en torno a una referencia conocida.

El puente está formado por cuatro resistencias dispuestas en una configuración en forma de cuadrado. Cuando el puente se encuentra equilibrado, la diferencia de potencial entre los nodos de salida es nula. Cualquier variación en una de las resistencias, como la producida por un sensor, rompe ese equilibrio y genera una tensión diferencial proporcional al cambio.

La simulación presenta dos circuitos para comparar ambos enfoques. En el circuito de la izquierda se utiliza un divisor de tensión convencional formado por una resistencia fija de 1 kΩ y un sensor PT100 (sensor de temperatura), midiendo la tensión en un único nodo. En el circuito de la derecha se emplea un puente de Wheatstone que incorpora también un PT100, midiendo la tensión diferencial entre dos puntos del puente.

En ambos casos es posible modificar la temperatura percibida por el sensor y observar el voltaje de salida. 

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/a24edb1346d4eef530d58777c21113a01268429c/Circuitos/Puente_Wheatstone_vs_Divisor%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2dn5q77z)

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/548ccb17-767f-4eaa-8950-9d9880ef673e">
</p>

## Caída de tensión en cable

Esta simulación permite analizar la caída de tensión que se produce en un cable de alimentación al suministrar corriente a una carga situada a cierta distancia, como un motor de corriente continua.

El circuito está formado por una fuente de tensión ajustable, con un voltímetro conectado en paralelo para medir la tensión de alimentación. El cable se modela mediante dos resistencias ajustables que representan el conductor de ida y el de vuelta. Al otro extremo del cable se conecta un motor de corriente continua, con un voltímetro en paralelo que permite medir la tensión que realmente llega a la carga. La simulación muestra también la corriente que circula por el cable.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/0fdf7ac8-fa7c-4090-ac4b-60b42817773b">
</p>


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Caida%20de%20tensi%C3%B3n%20en%20cable%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/25d5flua)

En la simulación se considera un cable AWG24 con una longitud de 40 metros por conductor. Dado que este calibre presenta una resistencia aproximada de 8,7 Ω por cada 100 m, la resistencia total del cable (ida y vuelta, 80 m) es de aproximadamente 7 Ω, repartida entre ambos conductores. Esta resistencia provoca una caída de tensión elevada cuando circula corriente hacia la carga. 

La tabla incluida a continuación muestra la relación entre los distintos calibres AWG, el diámetro del conductor, la corriente máxima recomendada y la resistencia por unidad de longitud, lo que permite seleccionar el calibre adecuado en función de la corriente y de la distancia de alimentación.

Además, la corriente que atraviesa el cable puede superar la corriente máxima recomendada para este calibre, del orden de 0,577 A, lo que puede dar lugar a sobrecalentamiento y posibles daños. La simulación pone de manifiesto la importancia de seleccionar correctamente la sección del cable en función de la distancia y de la corriente requerida por la carga.


<p align="center">
  <img width="450" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/2e5e3df5-a0dc-4aae-b41e-f4647fdeb8d0">
</p>

## Efecto de una fuente alterna en una resistencia

Esta simulación muestra el comportamiento de una resistencia conectada a una fuente de tensión alterna.

El circuito está formado por una fuente senoidal y una resistencia de 1 kΩ. Se representan de forma simultánea las gráficas de la tensión (en verde) y de la corriente (en marrón) en el dominio del tiempo.

Puede observarse que ambas señales están en fase, lo que indica que en una resistencia ideal la corriente varía de forma instantánea con la tensión aplicada, sin desfase entre ambas magnitudes.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/40d4b069a6c2c77afb9c225c3e5cd1a28555b216/Circuitos/Resistencia_en_alterna%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/223kmrpc)

<p align="center">
  <img width="650" src="https://github.com/user-attachments/assets/ada2a48d-8630-460f-8b2f-2246221bbfd8">
</p>

## Aplicación de Kirchhoff a la resolución de mallas

La resolución de mallas mediante las leyes de Kirchhoff es un método sistemático para analizar circuitos eléctricos complejos, basado en la aplicación de la ley de tensiones a cada lazo cerrado del circuito con el objetivo de calcular las corrientes que circulan por él.

Disponemos de una simulación realizada con Falstad de un circuito con dos mallas. El circuito se muestra junto con la resolución de las ecuaciones obtenidas aplicando las leyes de Kirchhoff, lo que permite calcular las corrientes de malla (I1, I2 e I3).

La simulación facilita la comprensión del procedimiento de planteamiento y resolución de mallas, así como la interpretación de las corrientes resultantes en cada rama del circuito.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Mallas%20Kirchhoff%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28uuqujt)

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/d67e28b2-0041-47fc-afbe-7c90c0c1af35">
</p>

