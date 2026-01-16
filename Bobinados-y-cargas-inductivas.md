Un bobinado o inductor es un componente electrónico que almacena energía en forma de campo magnético cuando circula corriente por él. Su comportamiento eléctrico depende tanto de su inductancia como de la variación temporal de la corriente, por lo que desempeña un papel fundamental en circuitos de filtrado, conmutación, almacenamiento de energía y control de corriente, especialmente en aplicaciones de potencia y en corriente alterna.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Carga y descarga de una bobina 

Esta simulación muestra el comportamiento de una bobina durante los procesos de establecimiento y desaparición de corriente, así como la evolución temporal de la tensión y de la corriente.

Al aplicar una tensión a la bobina, la corriente no varía de forma instantánea, sino que aumenta progresivamente debido a la oposición de la bobina a los cambios de corriente. Durante este proceso aparece una tensión en la bobina asociada a dicha variación de corriente. A medida que la corriente se estabiliza, la tensión en la bobina disminuye.

Cuando la alimentación se interrumpe, la bobina tiende a mantener la corriente que circulaba por ella. En esta fase, la corriente decrece progresivamente y la tensión en la bobina invierte su polaridad, reflejando la energía almacenada en el campo magnético que se libera hacia el circuito.

Las gráficas de tensión y corriente permiten visualizar este comportamiento característico de los elementos inductivos en el dominio del tiempo.
<br><br>

<p align="center">
  <img width="800" src="https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/f9e3ef71-b78a-4d5d-a46c-4605737df9c4">
</p>

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20bobina%20%5BLTSpice%5D)

A continuación tenemos otra simulación, en este caso con Falstad, en la que podemos variar los valores de inductancia, resistencia y cargar a voluntad con un interruptor.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/caf81c13-2428-4b82-9cca-f244a4ae79e7">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20bobina%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24ntdwwu)

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/7e5c02cf-681a-4b42-bf6a-468fd88f3bf3">
</p>


## Relé con transistor y diodo de flyback

Simulación del comportamiento de un relé, activado por un transistor. El interruptor podría simular una señal digital procedente de un microcontrolador. El diodo de flyback asegura que las sobretensiones producidas por el bobinado del relé en el momento del corte generado por el transistor, no afecten a este, asegurando un camino de vuelta adecuado.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/96c89a05-f788-4a7f-976a-f1882242818a)


* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rele%20con%20transistor%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2yctekme)
* Short de vídeo explicativo [AQUÍ](https://youtube.com/shorts/NVGFrNJNJF4?si=u71XH7yapiSMj_4W)
