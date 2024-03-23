# Función como diodo de flyback

Simulación del comportamiento de un relé, activado por un transistor. El diodo de flyback asegura que las sobretensiones producidas por el bobinado del relé en el momento del corte generado por el transistor, no afecten a este, asegurando un camino de vuelta adecuado.

[Enlace](https://github.com/aalonsopuig/Circuitos_electronicos/wiki/Bobinados-y-cargas-inductivas#rel%C3%A9-con-transistor-y-diodo-de-flyback)


***
# Regulación con zener

El zener permite fijar una tensión (tensión zener) entre sus extremos, permitiendo recortar tensiones más altas o poco estables. Para ello el zener requiere una resistencia entre la alimentación y el propio zener que le permita quemar la energía sobrante tras el recorte. 

**REGULACIÓN SOLO CON ZENER**

La simulación siguiente permite alterar el voltaje de la fuente, como la carga a la que se quiere alimentar con la tensión zener, que en este caso es de 12v.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ysg96vad)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/a538a7f6-d7e7-4de6-934e-6c7089544ba6)

**REGULACIÓN CON ZENER Y TRANSISTOR**

Otra opción es utilizar un zener con un transistor en modo seguidor de tensión, que permitirá entregar más corriente.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulaci%C3%B3n%20con%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ynw95syf)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d35031b1-9d2f-4071-afd8-29c78b9a2942)


***

# Puente de Graetz

El puente de Graetz o puente de diodos rectificadores permite hacer una rectificación de onda completa. La siguiente simulación permite visualizar las corrientes a través de los diferentes diodos, así como la señal antes y después del puente, tanto en tensión como en corriente.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Puente%20de%20Graetz%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ysurfng6)
* Video corto explicativo [AQUÍ](https://youtube.com/shorts/LWSc08TTnlQ?feature=share)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/1fdfe895-bcac-4385-9c79-3c0919af6fa4)


***

# Clamper positivo

El clamper positivo es un circuito que permite "desplazar" una señal con valores negativos y positivos al lado positivo. El condensador se carga con un tensión que se suma en siguientes ciclos a la señal de entrada para conseguir desplazar la tensión en la salida sin perder la forma de la señal.
Los valores de condensador y resistencia son importante para asegurar que el condensador no se descarga demasiado pronto alterando la forma de la señal. Como regla general, cuanto mayor el valor del condensador y resistencia mejor. La salida podría alimentar un circuito de alta impedancia, como un conversor A/D, un opamp, un MOSFET,...

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clamper%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrsd2kmy)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/46f9f7f0-860a-458b-8081-32f576ca2ebc)

Este tipo de circuito se utiliza entre otras cosas para:

* **Acondicionamiento de Señales en Circuitos Electrónicos**: En circuitos donde se necesitan niveles de voltaje específicos, los clamper positivos pueden ajustar señales de entrada para que encajen dentro de los rangos de voltaje necesarios para otros componentes del circuito.

* **Aplicaciones de Sensores y ADC** (Convertidores Analógico a Digital): En algunos casos, las señales de sensores pueden necesitar ser desplazadas hacia arriba para ser correctamente leídas por un ADC.

* **Circuitos de Protección**: En ciertos contextos, los clamper positivos pueden ser usados para prevenir que voltajes negativos dañen componentes sensibles.

***

# Diodos clamp de protección

Es habitual utilizar diodos Schottky de bajo Vf para asegurar que una señal no excede los límites de entrada de un dispositivo. Por ejemplo, si se utilizan conversores analógicos-digitales (ADC) que tengan un rango de 0 a 5v, su rango máximo absoluto es de -0.5 a 5.5v. Con dos diodos de este tipo se eliminaría el riesgo de que una sobretensión o una señal de amplitud superior pueda dañar el dispositivo.

En la simulación siguiente puede jugarse con varios parámetros para entender cómo una señal de entrada se ve recortada en la salida.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodos%20Clamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ympho3j3)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/b881aaac-36d9-4da5-afd0-b3b99f48ffa4)

Otra opción es sustituir el clamp superior por un zener del valor que queremos recortar. El zener por el solo podría hacer el recorte inferior y superior, pero mantenemos el diodo schottky, porque la Vf es menor y el recorte inferior es más cercano al cero.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Diodos%20Clamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ylsp9gsz)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/e80787d8-2669-45c2-9381-75a97a4300e0)

***

# Clipping con zener

Una combinación de dos diodos zener enfrentados permiten hacer un clipping (recorte) en valores positivos y negativos en el valor de aproximadamente Vz + Vf, dependiendo del valor de R y del voltaje de la señal de entrada.  

Uilizado en aplicaciones de audio y de procesamiento de señales para mantener la amplitud de la señal dentro de un rango específico, evitando la distorsión que podría ser causada por sobrecargas.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Clipping%20zener%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ykj26rng)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/018b1a83-668c-49f6-a996-135e373dd7f2)

