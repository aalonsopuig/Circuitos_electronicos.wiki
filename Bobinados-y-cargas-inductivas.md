Un bobinado o inductor es un componente electrónico que almacena energía en forma de campo magnético cuando circula corriente por él. Su comportamiento eléctrico depende tanto de su inductancia como de la variación temporal de la corriente, por lo que desempeña un papel fundamental en circuitos de filtrado, conmutación, almacenamiento de energía y control de corriente, especialmente en aplicaciones de potencia y en corriente alterna.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Carga y descarga de una bobina 

Esta simulación muestra el comportamiento de una bobina durante los procesos de establecimiento y desaparición de corriente, así como la evolución temporal de la tensión y de la corriente. Nos permite variar los valores de inductancia, resistencia y cargar a voluntad con un interruptor.

Al aplicar una tensión a la bobina, la corriente no varía de forma instantánea, sino que aumenta progresivamente debido a la oposición de la bobina a los cambios de corriente. Durante este proceso aparece una tensión en la bobina asociada a dicha variación de corriente. A medida que la corriente se estabiliza, la tensión en la bobina disminuye.

Cuando la alimentación se interrumpe, la bobina tiende a mantener la corriente que circulaba por ella. En esta fase, la corriente decrece progresivamente y la tensión en la bobina invierte su polaridad, reflejando la energía almacenada en el campo magnético que se libera hacia el circuito.

Las gráficas de tensión y corriente permiten visualizar este comportamiento característico de los elementos inductivos en el dominio del tiempo.
<br><br>


<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/caf81c13-2428-4b82-9cca-f244a4ae79e7">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Carga%20bobina%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24ntdwwu)
<BR><BR>

## Desfase entre corriente y tensión en una bobina

Esta simulación compara el comportamiento de una bobina y de una resistencia cuando se alimentan con una fuente de tensión alterna, mostrando las relaciones de fase entre la tensión y la corriente en cada caso.

En el circuito con resistencia, las gráficas de tensión (verde) y corriente (marrón) están en fase, lo que refleja el comportamiento resistivo ideal, en el que la corriente sigue instantáneamente a la tensión aplicada.

En el circuito con bobina, la corriente (marrón) se retrasa respecto a la tensión (verde), mostrando el desfase característico de los elementos inductivos en corriente alterna. Este desfase es consecuencia de la oposición de la bobina a los cambios de corriente y depende del valor de la inductancia y de la frecuencia de la señal aplicada.

La simulación permite observar de forma visual la diferencia fundamental entre cargas resistivas e inductivas en el dominio del tiempo.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/f140fe27-8225-4aa8-9fc7-83ac4ab52096">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/RL%20desfases%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cqfpgmf)
<br><br>

## Funcionamiento de un relé

Un relé es un dispositivo electromecánico que permite controlar una carga eléctrica mediante el accionamiento de un electroimán. Este electroimán está formado por una bobina que, al ser alimentada, genera un campo magnético capaz de mover un conjunto de contactos mecánicos.

Esta simulación muestra el funcionamiento básico de un relé accionado mediante un interruptor conectado a una fuente DC.

Al cerrar el interruptor, la corriente circula por la bobina del relé, generando un campo magnético que acciona el mecanismo interno y conmuta los contactos. Estos contactos permiten alimentar una bombilla conectada a una fuente de 220 V rms, ilustrando el uso del relé como elemento de control y aislamiento entre un circuito de baja tensión y una carga de mayor tensión.

Al abrir el interruptor, la corriente deja de circular por la bobina y el relé vuelve a su estado de reposo, desconectando la bombilla de la red. La simulación permite observar de forma clara el principio de funcionamiento de un relé y su aplicación como interfaz entre circuitos de distintas tensiones.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/92bc9110-da76-4a69-8975-23b18eff47f9">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rele%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/276jj2nn)
<br><br>

## Transformador: relación de tensiones y corrientes

Un transformador es un dispositivo electromagnético formado por dos bobinados acoplados magnéticamente que permite transferir energía eléctrica en corriente alterna entre dos circuitos, modificando los niveles de tensión y corriente sin conexión eléctrica directa entre ellos.

Esta simulación muestra un transformador con una relación de espiras de 10:1, alimentado con una tensión alterna de 220 V rms en el primario. El secundario alimenta una resistencia de carga.

Se representan las gráficas de tensión y corriente en el primario y en el secundario, permitiendo observar cómo la tensión se reduce en el secundario de acuerdo con la relación de transformación, mientras que la corriente aumenta en la proporción inversa. Asimismo, se muestran los valores de corriente eficaz en el primario y en el secundario.

La simulación permite comprobar de forma visual la relación entre tensiones y corrientes en un transformador ideal y entender cómo se adapta la energía suministrada a la carga manteniendo el equilibrio de potencia.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/ad489b58-f380-4995-90d4-426217083d6d">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Transformador%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/22qsc22r)


