Las resistencias son componentes electrónicos que se oponen al paso de la corriente eléctrica en un circuito. Se miden en ohmios (Ω) y se utilizan de forma sistemática para limitar la corriente, establecer niveles de tensión mediante divisores, polarizar componentes activos y proteger elementos sensibles frente a sobrecorrientes. Según su comportamiento, pueden clasificarse en resistencias fijas, variables y dependientes de otras magnitudes físicas.
<BR><BR>
En esta página veremos algunas simulaciones que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Caída de tensión en resistencia

Esta simulación muestra cómo se mide la caída de tensión en una resistencia utilizando un voltímetro, o un multímetro configurado en modo de medición de voltaje.

El circuito está formado por una batería ideal de 30 V y dos resistencias conectadas en serie, de 25 kΩ y 5 kΩ. El voltímetro se conecta en paralelo con la resistencia de 5 kΩ para medir la tensión que cae en ella.

Se asume que el voltímetro tiene una impedancia muy alta, por lo que su conexión no altera el funcionamiento del circuito. La simulación permite comprobar que la caída de tensión en cada resistencia depende de su valor y de la corriente que circula por el circuito, de acuerdo con la ley de Ohm.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Caida%20de%20tensi%C3%B3n%20en%20resistencia%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2alrbszp)


<p align="center">
  <img width="350" src="https://github.com/user-attachments/assets/076019da-642e-457f-92e5-a2173b09b459">
</p>
<BR><BR>

## Divisor de tensión con potenciómetro

Utilizando librería de potenciómetro importada en LTSpice, se realiza una simulación con wip automático (cambio del valor del dial) del potenciómetro para mostrar cómo la tensión a su salida va variando con el cambio de la posición del dial del potenciómetro.<br><br>


<p align="center">
  <img width="850" src="https://github.com/aalonsopuig/LTSpice_Circuitos/assets/57196844/08e298e9-af9d-4b19-8c72-03388f9b1056">
</p>

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Divisor%20de%20tensi%C3%B3n%20con%20potenci%C3%B3metro%20%5BLTSpice%5D)
<BR><BR>

## Caída de tensión en cable

Con el fin de ver el impacto de utilizar largos cables, esta simulación permite visualizar la caída de tensión que se produce en un cable al alimentar un motor DC que pide una corriente de unos pocos amperios. 

<p align="center">
  <img width="650" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/8e1562ed-479c-4524-8472-213212cd5d0b">
</p>

Las resistencias del cable de ida y vuelta debieran configurarse iguales. Para entender la resistencia adecuada del cable se puede utilizar una tabla de cables AWG en la que relacione la sección y longitud del cable con su resistencia (ver abajo).<br>
Para la simulación estamos considerando un cable AWG24 de 40 metros. Como puede verse la caída de tensión en muy grande y la corriente es alta para la especificación del cable, por lo que podríamos sobrecalentarlo y dañarlo.


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Caida%20de%20tensi%C3%B3n%20en%20cable%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/27sxeuwt)

<p align="center">
  <img width="450" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/2e5e3df5-a0dc-4aae-b41e-f4647fdeb8d0">
</p>
<BR><BR>

## Aplicación de Kirchhoff a la resolución de mallas

Disponemos de una simulación realizada con Falstad de un circuito con dos mallas. El circuito se muestra con la resolución de estas por teoremas de Kirchhoff para obtener las corrientes de mallas (I1, I2, e I3)

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Mallas%20Kirchhoff%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28uuqujt)

<p align="center">
  <img width="750" src="https://github.com/user-attachments/assets/d67e28b2-0041-47fc-afbe-7c90c0c1af35">
</p>

