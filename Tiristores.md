Los tiristores son una familia de dispositivos semiconductores utilizados principalmente para el control de potencia eléctrica. A diferencia de otros componentes, los tiristores pueden conmutar y mantener el paso de corriente una vez activados, permaneciendo en conducción hasta que la corriente cae por debajo de un determinado valor. Esta característica los hace especialmente adecuados para aplicaciones de control de energía en corriente alterna y continua.

Dentro de esta familia se incluyen dispositivos como el SCR, el DIAC y el TRIAC, cada uno con características y usos específicos. Los SCR permiten el control unidireccional de corriente, los DIAC se emplean como elementos de disparo simétrico y los TRIAC facilitan el control bidireccional en circuitos de corriente alterna.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Comportamiento de un SCR

Un SCR (Silicon Controlled Rectifier) es un dispositivo semiconductor de la familia de los tiristores que permite controlar el paso de corriente en un solo sentido mediante una señal de disparo aplicada a su compuerta, permaneciendo en conducción hasta que la corriente cae por debajo de su valor de mantenimiento.

Esta simulación permite estudiar el funcionamiento de un SCR en un circuito con alimentación alterna, controlando la energía entregada a una carga mediante una señal de disparo.

El SCR se alimenta a partir de una fuente senoidal y controla el paso de corriente hacia una carga ajustable. La activación del SCR se realiza mediante una señal de disparo de tipo PWM, cuyo duty cycle puede modificarse. Esta señal de activación se aplica a la compuerta del SCR a través de una resistencia R1 ajustable, que limita la corriente de disparo.

Cuando el SCR recibe un pulso de activación suficiente en su compuerta, entra en conducción y permite el paso de corriente hacia la carga. Una vez activado, el SCR permanece conduciendo hasta que la corriente cae por debajo de su corriente de mantenimiento, lo que ocurre de forma natural en el cruce por cero de la señal alterna de alimentación.

La simulación incluye tres gráficas en el dominio del tiempo, alineadas verticalmente, que muestran de forma simultánea la señal de activación, la señal de alimentación y la tensión en la carga. Esta disposición permite observar claramente la relación temporal entre el disparo del SCR, la forma de la señal de alimentación y el voltaje resultante aplicado a la carga.

De este modo puede analizarse cómo el momento y la duración de los pulsos de activación influyen en la energía entregada a la carga, ilustrando el uso del SCR en aplicaciones de control de potencia en corriente alterna, como reguladores de luz o control de calefactores.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/d91d71c7-69e5-4aa7-9b2d-8dbf488edf4f">
</p>

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/SCR%20tester%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ypq938ph)
<BR><BR>

## Comportamiento DIAC

Un DIAC es un dispositivo semiconductor bidireccional de la familia de los tiristores que permanece bloqueado hasta que la tensión aplicada entre sus terminales supera un determinado voltaje de ruptura, momento en el que entra bruscamente en conducción y permanece así mientras la corriente no desciende por debajo de su corriente de mantenimiento.

Comportamiento de un DIAC

Los DIAC se utilizan habitualmente como elementos de disparo de TRIAC en aplicaciones de control de fase, como reguladores de luz (dimmer) y controles de velocidad de motores en corriente alterna.

A continuación se muestra una simulación que permite entender el funcionamiento de un DIAC en un circuito alimentado con una señal senoidal. El DIAC permanece bloqueado mientras la tensión aplicada no alcanza su voltaje de ruptura. Una vez superado este umbral, el DIAC conduce y permite el paso de corriente hacia la carga, manteniéndose en conducción hasta que la corriente cae por debajo de la corriente de mantenimiento.

La simulación incluye una carga ajustable, el DIAC y la referencia a masa, así como cuatro gráficas en el dominio del tiempo alineadas verticalmente. Estas gráficas muestran la señal de alimentación, la tensión en la carga, la tensión en el DIAC y la corriente que circula por el circuito, lo que permite observar de forma clara y sincronizada el momento de disparo del DIAC y su comportamiento durante cada semiciclo.

<p align="center">
  <img width="500" src="https://github.com/user-attachments/assets/e7e12a9f-b481-4a6e-9574-30906a576385">
</p>

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/DIAC%20tester%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrkfl6wo)

<BR><BR>

## Dimmer con TRIAC y DIAC

Un DIAC es un dispositivo semiconductor bidireccional que permanece bloqueado hasta que la tensión entre sus terminales supera un determinado voltaje de ruptura, momento en el que conduce bruscamente. Un TRIAC es un tiristor bidireccional que, una vez disparado por su compuerta, permite el paso de corriente en ambos sentidos hasta que la corriente cae por debajo de su valor de mantenimiento. En los reguladores de luz, el DIAC se utiliza como elemento de disparo del TRIAC, asegurando una activación simétrica y repetible en cada semiciclo de la señal alterna.

La siguiente simulación muestra un control de la tensión eficaz (Vrms) aplicada a una bombilla incandescente mediante control de fase. El TRIAC se encuentra en serie con la bombilla y la fuente de alimentación de 220 V rms, regulando la fracción de cada semiciclo durante la cual la carga recibe energía.

El circuito de disparo está formado por una resistencia fija R2, un potenciómetro R1 y un condensador de 1 µF conectados a la red de alimentación. A medida que avanza cada semiciclo de la tensión alterna, el condensador se carga a través de R2 y R1. La velocidad de carga depende del valor ajustado en R1.

Cuando la tensión en el condensador alcanza el voltaje de ruptura (Vbo) del DIAC, este entra en conducción y el condensador se descarga rápidamente a través del DIAC, generando un pulso de corriente que dispara la compuerta del TRIAC. Una vez activado, el TRIAC permanece conduciendo hasta el siguiente cruce por cero de la corriente.

Al variar el valor de R1 se modifica el instante de disparo dentro de cada semiciclo, cambiando el ángulo de fase de activación del TRIAC y, por tanto, la tensión eficaz aplicada a la bombilla. Este principio es la base de los reguladores de luz (dimmers) clásicos utilizados en instalaciones domésticas.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/01b93ea6-6ed0-4cc3-b54d-dd8c6f926a51">
</p>

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Dimmer%20con%20TRIAC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/258wuday)

