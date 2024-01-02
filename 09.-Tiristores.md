# Comportamiento SCR

Se muestra a continuación una simulación que permite entender el funcionamiento de un SCR en un circuito, tanto DC como AC, con activación por pulsos de amplitud (Duty Cycle) configurable, en el que se puede observar la respuesta en una carga. Las gráficas estacadas permiten ver en paralelo la señal de activación, la de alimentación y el voltaje resultante en la carga (salida)

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/SCR%20tester%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ypq938ph)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d394f1a1-b882-4f0e-aa66-d37460e4837b)


***
# Comportamiento DIAC

Los DIACs son comúnmente usados para activar TRIACs en aplicaciones de control de fase, como en reguladores de luz (dimmer) y controles de velocidad de motores. 

A continuación se muestra una simulación que permite entender el funcionamiento de un DIAC en un circuito, con activación al superar un voltaje de ruptura y se mantiene mientras la corriente no baje de la corriente de mantenimiento.

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/DIAC%20tester%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yrkfl6wo)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/2f4622b5-1bd7-497d-87ea-51f1908462ec)


***
# Dimmer con TRIAC y DIAC

La siguiente simulación muestra un control de la tensión eficaz (Vrms) aplicado a una bombilla incandescente. 
A medida que aumenta la tensión de alimentación, el condensador se carga a través de R1 y R2, aumentando la tensión entre sus placas. Cuando este alcanza el valor de ruptura (Vbo) del DIAC, este se cierra y el condensador se descarga por el DIAC, produciendo un pulso repentino, que dispara el TRIAC. El ángulo de fase de activación del TRIAC se puede variar con R1, que controla la velocidad de carga del condensador.

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Dimmer%20con%20TRIAC%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ypkv525p)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/c417a28b-fc90-4e6e-a7fd-d7a7c8e78a2b)
