Un diodo es un componente semiconductor que permite el paso de corriente en un único sentido y la bloquea en el sentido contrario. Este comportamiento no lineal lo convierte en un elemento fundamental para funciones como la rectificación, la protección frente a polaridades incorrectas, la limitación de tensiones y el tratamiento básico de señales en numerosos circuitos electrónicos.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Rectificación de media onda

Esta simulación muestra el funcionamiento de un rectificador de media onda mediante un diodo y una resistencia de carga.

Se representan las gráficas en el dominio del tiempo de la tensión y la corriente tanto en la fuente alterna como en la resistencia de carga. Durante los semiciclos en los que el diodo está polarizado directamente, la corriente circula y aparece tensión en la carga. En los semiciclos opuestos, el diodo queda polarizado inversamente, bloqueando el paso de corriente y anulando la tensión en la resistencia.

La simulación permite observar cómo la señal alterna de entrada se transforma en una señal pulsante de una sola polaridad en la carga, así como la relación entre tensión y corriente en cada punto del circuito durante el proceso de rectificación.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/7fe81858-6d9c-4c79-8bb0-02bd7104157d">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rectificacion_media_onda%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2a4k2x3s)
<BR><BR>

## Puente de Graetz (rectificación de onda completa)

El puente de Graetz, o puente rectificador de diodos, permite realizar una rectificación de onda completa a partir de una señal de tensión alterna.

En esta simulación se visualizan las corrientes que circulan a través de los distintos diodos del puente, así como las señales de tensión y de corriente antes y después del proceso de rectificación. Durante cada semiciclo de la señal de entrada, un par de diodos conduce mientras el otro permanece bloqueado, de modo que la corriente en la carga mantiene siempre el mismo sentido.

La simulación permite observar cómo la señal alterna de entrada se transforma en una señal pulsante de doble alternancia en la carga, así como el reparto de corrientes en los diodos que componen el puente.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/b6b36623-0c82-4dd1-a053-97b497f91055">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Puente%20de%20Graetz%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/286u7rmv)
* Video corto explicativo [AQUÍ](https://youtube.com/shorts/LWSc08TTnlQ?feature=share)
<BR><BR>

## Diodo de flyback en una carga inductiva

Esta simulación muestra el uso de un diodo de flyback para proteger un circuito cuando se alimenta una carga inductiva, como una bobina, mediante un interruptor.

Al cerrar el interruptor, la corriente circula por la bobina y se establece un campo magnético en su interior. Cuando el interruptor se abre y se interrumpe la alimentación, la bobina tiende a mantener la corriente que circulaba por ella, generando una tensión elevada de polaridad opuesta.

El diodo de flyback proporciona un camino de descarga para esa corriente en el momento del corte, permitiendo que la energía almacenada en el campo magnético se disipe de forma controlada a través de la bobina y del propio diodo. La simulación permite observar cómo el diodo limita la sobretensión generada y evita picos de tensión elevados en el circuito.

<p align="center">
  <img width="500" src="https://github.com/user-attachments/assets/b4d5a644-2ae2-4879-a4dd-df4184eb16ba">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodo_flyback%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/23fdg9lm)
<BR><BR>


## Regulación de tensión con diodo Zener

El diodo Zener permite fijar una tensión aproximadamente constante entre sus terminales cuando trabaja en su zona de ruptura inversa. Este comportamiento se utiliza para estabilizar tensiones de alimentación, recortando variaciones de la fuente o pequeñas inestabilidades.

Para que el diodo Zener funcione correctamente es necesaria una resistencia en serie entre la fuente de alimentación y el propio Zener, que limite la corriente y disipe la energía sobrante tras el recorte de tensión.

### Regulación solo con Zener

En esta simulación se utiliza únicamente un diodo Zener para obtener una tensión estabilizada de 12 V. Es posible variar el voltaje de la fuente y el valor de la carga conectada a la salida, observando cómo la tensión se mantiene aproximadamente constante dentro de los límites de funcionamiento del Zener.En esta simulación se utiliza únicamente un diodo Zener para obtener una tensión estabilizada. El Zener empleado presenta una tensión Zener (Vf) de 12,1 V, por lo que la tensión de salida se sitúa aproximadamente en ese valor. Es posible variar el voltaje de la fuente y el valor de la carga conectada a la salida, observando cómo la tensión se mantiene próxima a la tensión Zener dentro de los límites de funcionamiento del circuito.

En este tipo de regulación, la corriente disponible para la carga suele estar limitada a valores del orden de decenas de miliamperios, dependiendo del modelo de Zener y valor de resistencia.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/db02b944-2520-4013-b031-b64cdbecb17b">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ysg96vad)


### Regulación con Zener y transistor

En esta segunda simulación se emplea un diodo Zener junto con un transistor configurado como seguidor de tensión. El Zener utilizado tiene una tensión Zener (Vf) de 5,6 V, que actúa como referencia.

La tensión de salida es aproximadamente igual a la tensión del Zener menos la caída base-emisor del transistor. En este caso, al restar una caída típica de unos 0,7 V, la tensión de salida resulta de aproximadamente 4,9 V.

Esta simulación permite seleccionar entre una fuente de alimentación continua estable de 12 V y una fuente de 10,8 V con fluctuaciones de tensión (ripple), simulando el comportamiento de una fuente de alimentación no regulada. De este modo puede observarse cómo el conjunto Zener-transistor atenúa las variaciones de la tensión de entrada y proporciona una salida más estable.

En esta configuración, el transistor se encarga de suministrar la corriente a la carga, permitiendo entregar corrientes considerablemente mayores, del orden de cientos de miliamperios o incluso algunos amperios, dependiendo del transistor empleado.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/68dff2c9-7dd3-462b-b2ee-a90373027c89">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ynw95syf)

La comparación entre ambas simulaciones permite apreciar las diferencias entre la regulación simple con Zener y la regulación asistida por transistor, tanto en capacidad de corriente como en nivel de tensión de salida.
<BR><BR>

## LED con resistencia limitadora

Esta simulación muestra el funcionamiento básico de un LED rojo alimentado a través de una resistencia limitadora de corriente, con una fuente de tensión continua ajustable.

Tanto el valor de la tensión de la fuente como el valor de la resistencia pueden modificarse. Se incluyen voltímetros para medir la tensión en la fuente, en el LED y en la resistencia, lo que permite observar cómo se reparte la caída de tensión en el circuito.

La simulación permite comprobar que la suma de la caída de tensión en el LED y de la caída de tensión en la resistencia es igual a la tensión suministrada por la fuente, de acuerdo con la segunda ley de Kirchhoff, que establece que la suma algebraica de las tensiones en una malla cerrada es cero.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/91200679-f47e-4311-9afa-41b3137c3d8c">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodo_Led%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cbmycmj)
<BR><BR>

## Clamper positivo (fijador positivo)

El clamper positivo es un circuito que permite desplazar una señal alterna de forma que sus valores queden situados mayoritariamente en el lado positivo del eje de tensiones, manteniendo prácticamente intacta la forma de la señal original. A diferencia de un rectificador, el clamper no elimina semiciclos, sino que añade un desplazamiento en continua.

El circuito está formado por un condensador, un diodo y una resistencia. Su funcionamiento se basa en la carga del condensador durante uno de los semiciclos de la señal de entrada y en la suma de la tensión almacenada en el condensador a la señal en los semiciclos siguientes.

Durante el semiciclo negativo de la señal de entrada, el diodo entra en conducción y permite que el condensador se cargue hasta un valor próximo al valor pico de la señal de entrada, teniendo en cuenta la caída de tensión del diodo. En la práctica, el nivel mínimo de la señal de salida queda próximo a 0 V (o ligeramente por debajo, dependiendo del diodo utilizado).

En el semiciclo positivo, el diodo queda bloqueado y el condensador mantiene su carga. La tensión almacenada en el condensador se suma a la señal de entrada, provocando que toda la señal quede desplazada hacia valores positivos. De este modo, la señal conserva su forma, pero su nivel medio se incrementa.

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/56f0edd6-5fc9-42e2-9b3b-21cd1d30579d">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clamper%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24czgte6)

Para que este comportamiento sea correcto, es fundamental que la constante de tiempo del circuito RC sea suficientemente grande (τ = R·C). El condensador no debe descargarse de forma apreciable entre semiciclos, ya que esto provocaría una distorsión de la señal. Como regla práctica, la constante de tiempo debe ser al menos unas diez veces mayor que el período de la señal de entrada. La resistencia debe ser suficientemente grande para no descargar el condensador entre ciclos, pero no excesivamente alta si se desea que el circuito responda adecuadamente a variaciones lentas de la amplitud de la señal de entrada.

Por ejemplo, para una señal de 40 Hz, cuyo período es de 25 ms, se puede elegir una constante de tiempo del orden de 250 ms o superior. Con una resistencia de por ejemplo 1 MΩ, esto conduce a un valor de condensador del orden de 250 nF, que garantiza que el condensador mantenga su carga entre ciclos y que la señal de salida conserve su forma.

Este tipo de circuito se utiliza habitualmente en:

* Acondicionamiento de señales, para adaptar señales alternas a rangos de tensión compatibles con otros circuitos.

* Interfaz con sensores y convertidores analógico-digital, cuando se requiere evitar tensiones negativas en la entrada.

* Etapas de entrada de circuitos analógicos y digitales de alta impedancia, como amplificadores operacionales, entradas ADC o compuertas MOSFET.

### Comparación con elevación por divisor de tensión.

Existen diferencias importantes entre el uso de un clamper y el empleo de un [divisor de tensión con condensador de acoplo](https://github.com/aalonsopuig/Circuitos_electronicos/wiki/Condensador#elevador-de-nivel-con-acoplo-capacitivo-y-divisor-de-tensión).

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/29169ef9-e814-453b-abb8-cdb7e5899a8c">
</p>

El clamper puede desplazar una señal prácticamente sin depender de su frecuencia, incluso a frecuencias muy bajas, siempre que la constante de tiempo RC sea suficientemente grande. En este caso, el condensador no actúa como un filtro paso alto clásico, sino como un elemento de almacenamiento de carga que mantiene el desplazamiento de nivel entre ciclos.

Por el contrario, el uso de un divisor de tensión con un condensador de acoplo introduce necesariamente un comportamiento de filtro paso alto, lo que atenúa las componentes de baja frecuencia y puede distorsionar la señal si su frecuencia se aproxima a la frecuencia de corte del circuito.

Además, el clamper conserva la forma de señales no senoidales, como señales cuadradas, mientras que en configuraciones basadas en divisores y acoplos capacitivos la forma de onda puede verse alterada, especialmente en los flancos y niveles de continua.

En la práctica, aunque los clamper pueden utilizarse para desplazar señales, en la mayoría de entradas de amplificadores se emplea un divisor de tensión para fijar un punto de polarización estable. 

Los clamper se utilizan principalmente en aplicaciones específicas de acondicionamiento de señal, cuando se desea desplazar una señal alterna sin modificar su forma y la carga presenta una impedancia elevada, como en ciertas etapas de procesado analógico o en la adaptación a entradas de ADC.
<BR><BR>

## Clamping de protección

Los diodos Schottky son diodos semiconductores caracterizados por una baja caída de tensión directa (Vf) y una conmutación rápida. Estas propiedades los hacen especialmente adecuados para la protección de entradas de circuitos electrónicos frente a sobretensiones.

En muchas aplicaciones, como en las entradas de convertidores analógico–digitales o amplificadores operacionales, la señal de entrada solo puede mantenerse dentro de un rango de tensión determinado. Por ejemplo, un ADC con alimentación de 0 a 5 V suele admitir tensiones de entrada comprendidas aproximadamente entre −0,5 V y 5,5 V como valores máximos absolutos.

La utilización de dos diodos Schottky conectados a los niveles de referencia superior (Vsup) e inferior (Vinf) permite limitar la señal de entrada a ese rango seguro. Cuando la señal supera alguno de estos niveles, el diodo correspondiente entra en conducción y recorta la señal, evitando que alcance valores peligrosos. El nivel exacto de recorte depende de la tensión directa Vf del diodo utilizado.

La simulación permite modificar los valores de Vsup y Vinf, así como seleccionar entre una señal de entrada senoidal o cuadrada con frecuencia configurable. En el dominio del tiempo se muestran tanto la señal de entrada como la señal de salida, indicando sus valores máximos y mínimos de tensión.

De este modo puede observarse cómo los diodos clamp protegen la entrada del circuito limitando la amplitud de la señal y cómo el nivel de recorte está directamente relacionado con la caída de tensión directa de los diodos Schottky empleados.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/041940ea-7ae7-49b5-8369-3b22f4e386ee">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodos%20Clamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/22owdaku)

Otra opción es sustituir el clamp superior por un zener del valor que queremos recortar. El zener por el solo podría hacer el recorte inferior y superior, pero mantenemos el diodo schottky, porque la Vf es menor y el recorte inferior es más cercano al cero.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/f47961ee-f69a-4093-88f5-e08c8d5635e9">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/e80787d8-2669-45c2-9381-75a97a4300e0). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ylsp9gsz)
<BR><BR>

## Clipping con diodos Zener

El clipping es una técnica de procesamiento de señal que consiste en recortar de forma intencionada la amplitud de una señal cuando supera determinados niveles de tensión. A diferencia del clamping, cuyo objetivo principal es la protección frente a sobretensiones, el clipping forma parte del funcionamiento normal del circuito y se utiliza deliberadamente para limitar o modificar la forma de la señal.

En aplicaciones de audio, como en pedales de guitarra y etapas de preamplificación, el clipping se emplea para controlar la amplitud de la señal y generar distintos tipos de distorsión, que dependen del tipo de diodos utilizados y de los niveles de recorte establecidos.

En esta simulación se utiliza una combinación de dos diodos Zener conectados en oposición, lo que permite realizar un recorte simétrico de la señal tanto en el semiciclo positivo como en el negativo. El nivel de clipping se sitúa aproximadamente en los valores ±(Vz + Vf), donde Vz es la tensión Zener y Vf la caída directa del diodo en conducción directa, dependiendo además del valor de la resistencia en serie y de la amplitud de la señal de entrada.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/07c1e96e-c3f4-4fc7-a44b-a81522d58964">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clipping%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/25amxgdy)


