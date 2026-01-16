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

## Relé con transistor y diodo de flyback

Un relé es un dispositivo electromecánico que permite controlar una carga eléctrica mediante el accionamiento de un electroimán. Este electroimán está formado por una bobina que, al ser alimentada, genera un campo magnético capaz de mover un conjunto de contactos mecánicos.

Esta simulación muestra el funcionamiento de un relé accionado mediante un transistor, una configuración habitual cuando se controla una carga inductiva desde una señal digital, como la procedente de un microcontrolador.

El interruptor simula la señal de control que activa o desactiva el transistor, permitiendo el paso de corriente por el bobinado del relé. Cuando el transistor conduce, el relé se energiza y conmuta sus contactos. Al cortar la conducción, el bobinado del relé tiende a mantener la corriente, generando una sobretensión elevada.

El diodo de flyback proporciona un camino de circulación para esa corriente en el momento del corte, limitando la sobretensión generada por la bobina y protegiendo al transistor de posibles daños. La simulación permite visualizar la importancia del diodo de protección en circuitos que incorporan cargas inductivas.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/96c89a05-f788-4a7f-976a-f1882242818a)


* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rele%20con%20transistor%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2yctekme)
* Short de vídeo explicativo [AQUÍ](https://youtube.com/shorts/NVGFrNJNJF4?si=u71XH7yapiSMj_4W)
<BR><BR>

## Regulación con zener

El zener permite fijar una tensión (tensión zener) entre sus extremos, permitiendo recortar tensiones más altas o poco estables. Para ello el zener requiere una resistencia entre la alimentación y el propio zener que le permita quemar la energía sobrante tras el recorte. 

**REGULACIÓN SOLO CON ZENER**

La simulación siguiente permite alterar el voltaje de la fuente, como la carga a la que se quiere alimentar con la tensión zener, que en este caso es de 12v.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ysg96vad)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/a538a7f6-d7e7-4de6-934e-6c7089544ba6)

**REGULACIÓN CON ZENER Y TRANSISTOR**

Otra opción es utilizar un zener con un transistor en modo seguidor de tensión, que permitirá entregar más corriente.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ynw95syf)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d35031b1-9d2f-4071-afd8-29c78b9a2942)
<BR><BR>

## Clamper positivo

El clamper positivo es un circuito que permite "desplazar" una señal con valores negativos y positivos al lado positivo. El condensador se carga con un tensión que se suma en siguientes ciclos a la señal de entrada para conseguir desplazar la tensión en la salida sin perder la forma de la señal.
Los valores de condensador y resistencia son importante para asegurar que el condensador no se descarga demasiado pronto alterando la forma de la señal. Como regla general, cuanto mayor el valor del condensador y resistencia mejor. La salida podría alimentar un circuito de alta impedancia, como un conversor A/D, un opamp, un MOSFET,...

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clamper%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrsd2kmy)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/46f9f7f0-860a-458b-8081-32f576ca2ebc)

Este tipo de circuito se utiliza entre otras cosas para:

* **Acondicionamiento de Señales en Circuitos Electrónicos**: En circuitos donde se necesitan niveles de voltaje específicos, los clamper positivos pueden ajustar señales de entrada para que encajen dentro de los rangos de voltaje necesarios para otros componentes del circuito.

* **Aplicaciones de Sensores y ADC** (Convertidores Analógico a Digital): En algunos casos, las señales de sensores pueden necesitar ser desplazadas hacia arriba para ser correctamente leídas por un ADC.

* **Circuitos de Protección**: En ciertos contextos, los clamper positivos pueden ser usados para prevenir que voltajes negativos dañen componentes sensibles.
<BR><BR>

## Diodos clamp de protección

Es habitual utilizar diodos Schottky de bajo Vf para asegurar que una señal no excede los límites de entrada de un dispositivo. Por ejemplo, si se utilizan conversores analógicos-digitales (ADC) que tengan un rango de 0 a 5v, su rango máximo absoluto es de -0.5 a 5.5v. Con dos diodos de este tipo se eliminaría el riesgo de que una sobretensión o una señal de amplitud superior pueda dañar el dispositivo.

En la simulación siguiente puede jugarse con varios parámetros para entender cómo una señal de entrada se ve recortada en la salida.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodos%20Clamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ympho3j3)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/b881aaac-36d9-4da5-afd0-b3b99f48ffa4)

Otra opción es sustituir el clamp superior por un zener del valor que queremos recortar. El zener por el solo podría hacer el recorte inferior y superior, pero mantenemos el diodo schottky, porque la Vf es menor y el recorte inferior es más cercano al cero.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodos%20Clamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ylsp9gsz)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/e80787d8-2669-45c2-9381-75a97a4300e0)
<BR><BR>

## Clipping con zener

Una combinación de dos diodos zener enfrentados permiten hacer un clipping (recorte) en valores positivos y negativos en el valor de aproximadamente Vz + Vf, dependiendo del valor de R y del voltaje de la señal de entrada.  

Uilizado en aplicaciones de audio y de procesamiento de señales para mantener la amplitud de la señal dentro de un rango específico, evitando la distorsión que podría ser causada por sobrecargas.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clipping%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ykj26rng)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/018b1a83-668c-49f6-a996-135e373dd7f2)

