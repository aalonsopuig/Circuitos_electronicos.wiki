Las fuentes y reguladores de tensión son los elementos encargados de suministrar energía eléctrica de forma controlada a los circuitos electrónicos. Su función es proporcionar niveles de tensión adecuados y estables, independientemente de las variaciones de carga o de la fuente de alimentación original.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Fuente de alimentación lineal básica

Este circuito muestra una fuente de alimentación lineal básica con varias etapas. Una primera de transformación y rectificación de la señal con un puente de Graetz, una etapa de filtrado con un condensador electrolítico y varias etapas de regulación, con reguladores lineales y con un Zener.

<p align="center">
  <img width="650" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/f9b79825-d7c3-4eb7-8e36-e2f161683d03">
</p>

* [Versión Kicad](https://github.com/aalonsopuig/KiCad_Ejemplos/tree/main/Fuente%20de%20alimentaci%C3%B3n) (Solo esquemático)
* Video corto explicativo [AQUÍ](https://www.youtube.com/watch?v=sVPSHu6qQNg)

<p align="center">
  <img width="850" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/b766ac7e-1976-4034-bc59-6ea938801957">
</p>

Circuito montado en protoboard (Sin etapa Zener):

<p align="center">
  <img width="650" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/891faedc-d6c7-4876-89d6-77574dc51a64">
</p>

**Listado de componentes**:
* Puente de Graetz (Rectificador de onda completa)
* Condensador electrolítico 1000uF
* Condensador electrolítico 10uF
* 3 Condensadores poliéster 100nF
* Condensador 10nF
* Diodo
* 2 Resistencia 1K 
* Resistencia 100 ohm
* Potenciómetro 10K
* Regulador LM7805
* Regulador variable LM317
* Zener 12v
* Transformador 220v (entrada) a 16v (salida) para alimentar el circuito

