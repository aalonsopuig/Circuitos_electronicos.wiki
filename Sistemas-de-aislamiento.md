Los sistemas de aislamiento se utilizan para separar eléctricamente distintos bloques de un circuito, evitando que corrientes o tensiones no deseadas se transmitan de una parte a otra. Este aislamiento, conocido como aislamiento galvánico, es fundamental para proteger equipos, mejorar la seguridad de las personas y reducir interferencias y ruidos eléctricos.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Adaptación de niveles de tensión con optoacoplador

Un optoacoplador puede utilizarse para adaptar niveles de tensión en una señal de forma unidireccional, manteniendo aislamiento galvánico entre el circuito de entrada y el de salida. La frecuencia máxima a la que puede trabajar depende del modelo y de sus tiempos de conmutación. Como referencia orientativa, un 4N35 se utiliza típicamente en aplicaciones lentas (del orden de cientos de hercios), mientras que optoacopladores rápidos como el 6N136 pueden trabajar en rangos mucho más altos (del orden de MHz), siempre que el circuito de polarización sea el adecuado.

La simulación siguiente muestra dos configuraciones de salida: una en la que la señal se mantiene sin invertir y otra en la que la señal se invierte. Esto se consigue eligiendo una topología equivalente a “cátodo común” o “ánodo común” en la etapa de salida, según dónde se tome la señal y cómo se conecte la resistencia de pull-up o pull-down.

De este modo puede observarse cómo el optoacoplador permite traducir niveles lógicos entre diferentes tensiones de alimentación y, a la vez, decidir si la salida conserva o invierte el sentido lógico de la entrada.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/3da67532-914f-4f07-9f6f-57aaa49188eb">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Optoacoplador%20adaptacion%20niveles%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ywv544ra)
* [Video corto explicativo](https://youtube.com/shorts/FKAMCZZeUDs?feature=share)
<BR><BR>

## Aislamiento de un circuito con relé mediante optoacoplador

Esta simulación muestra cómo aislar eléctricamente un circuito de señal de un circuito de potencia que incluye un relé y un transistor, utilizando un optoacoplador como elemento de separación.

El optoacoplador permite transmitir la señal de control mediante luz, evitando cualquier conexión eléctrica directa entre ambas partes del circuito. De este modo, las perturbaciones, picos de tensión o fallos presentes en el circuito del relé no se propagan hacia el circuito de control.

Para que el aislamiento galvánico sea completo, cada parte del circuito debe alimentarse con una fuente de tensión independiente, sin compartir ningún nodo, ni siquiera la referencia de masa. En aplicaciones reales, esta separación suele lograrse mediante el uso de fuentes DC-DC aisladas para alimentar el lado de potencia.

La simulación permite observar cómo una señal de baja potencia puede accionar de forma segura un relé, manteniendo aislado el circuito de control, lo que resulta especialmente útil en sistemas industriales, automatización y control de cargas.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/9919672c-92af-40a2-950b-fba8c4e520b8">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Optoacoplador%20aislamiento%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/266s7klb)

