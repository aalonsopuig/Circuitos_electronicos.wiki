Un transistor bipolar es un dispositivo semiconductor de tres terminales capaz de controlar una corriente elevada mediante una corriente mucho menor. Gracias a este principio, los transistores bipolares se utilizan tanto como amplificadores de señal como interruptores electrónicos, constituyendo uno de los elementos fundamentales de la electrónica analógica y de potencia.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Transistor bipolar como conmutador

Esta simulación muestra el uso de un transistor bipolar como conmutador, tanto en configuración NPN como en configuración PNP, observando la transición entre los estados de corte y saturación.

Cuando la señal de entrada no polariza adecuadamente la unión base-emisor, el transistor permanece en corte y no conduce, por lo que la carga no recibe corriente. Cuando la señal de entrada supera el umbral de conducción, el transistor entra en conducción y puede saturarse, actuando como un interruptor cerrado.

En ambos montajes, la señal de salida queda invertida respecto a la señal de entrada, ya que el transistor conmuta la carga desde el lado alto o el lado bajo del circuito según la configuración elegida.

La simulación permite variar la tensión máxima de los pulsos de entrada para ver cómo afecta al paso entre corte, conducción y saturación en transistores NPN y PNP.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/50d932e2-f19c-49f7-a1cf-42defa4ea159">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT_como_conmutador_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28lr5pve)
* Vídeo explicativo [AQUÍ](https://youtu.be/EqQOYnDLu1M)
<BR><BR>

## Relé con transistor y diodo de flyback

Un relé es un dispositivo electromecánico que permite controlar una carga eléctrica mediante el accionamiento de un electroimán. Este electroimán está formado por una bobina que, al ser alimentada, genera un campo magnético capaz de mover un conjunto de contactos mecánicos.

Esta simulación muestra el funcionamiento de un relé accionado mediante un transistor, una configuración habitual cuando se controla una carga inductiva desde una señal digital, como la procedente de un microcontrolador.

El interruptor simula la señal de control que activa o desactiva el transistor, permitiendo el paso de corriente por el bobinado del relé. Cuando el transistor conduce, el relé se energiza y conmuta sus contactos. Al cortar la conducción, el bobinado del relé tiende a mantener la corriente, generando una sobretensión elevada.

El diodo de flyback proporciona un camino de circulación para esa corriente en el momento del corte, limitando la sobretensión generada por la bobina y protegiendo al transistor de posibles daños. La simulación permite visualizar la importancia del diodo de protección en circuitos que incorporan cargas inductivas.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/15359e29-7547-4765-bbe4-ac9488837d92">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Rele%20con%20transistor%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/2yctekme)
* Short de vídeo explicativo [AQUÍ](https://youtube.com/shorts/NVGFrNJNJF4?si=u71XH7yapiSMj_4W)
<BR><BR>

## Transistor bipolar como seguidor de tensión

Esta simulación muestra el funcionamiento del transistor bipolar en configuración de colector común (seguidor de tensión), tanto con transistor NPN como con transistor PNP.

En la configuración NPN, el colector se conecta a la alimentación positiva y la salida se toma en el emisor. En la configuración PNP, el emisor se conecta a la alimentación positiva a través de una resistencia Re y la salida también se toma en el emisor, mientras que el colector queda referenciado a masa. En ambos casos, la característica común es que la señal de salida se obtiene en el emisor.

El transistor no amplifica tensión, sino que hace que la tensión de salida siga a la de entrada con un desplazamiento aproximado igual a la caída base-emisor.

- En el caso del NPN: **Vout ≈ Vin − Vbe** donde Vbe es aproximadamente 0,6–0,7 V cuando el transistor conduce.

- En el caso del PNP: **Vout ≈ Vin + Veb** siendo Veb la caída equivalente entre emisor y base (también del orden de 0,6–0,7 V), teniendo en cuenta la polaridad del PNP.

El simulador permite variar la tensión continua de entrada y observar cómo cambia la tensión de salida de forma correspondiente, mostrando que la ganancia en tensión es cercana a 1. La utilidad principal de esta configuración es la adaptación de impedancias: el transistor presenta alta impedancia de entrada y puede suministrar más corriente a la carga que la fuente de señal original.

En ambos casos (NPN y PNP) la impedancia de salida es baja comparada con la de la fuente de entrada, aunque no tan baja como la de un amplificador operacional en seguidor. Puede considerarse una etapa de salida de impedancia media-baja, adecuada para excitar cargas moderadas.

Aplicaciones típicas en la práctica incluyen:

- Etapas buffer entre un divisor de tensión y una carga que no debe alterar el valor del divisor.

- Adaptación entre una señal de control y una carga que requiere más corriente.

- Etapas de salida previas a cargas como LEDs, pequeños relés (con precaución) o entradas de otros circuitos.

- Etapas de salida en amplificadores discretos (como parte de una etapa push-pull).

La simulación incluye una resistencia de carga ajustable conectada a la salida en ambos casos. En el NPN, al disminuir la impedancia de carga aumenta la corriente demandada y puede observarse cómo el margen de tensión disponible condiciona el seguimiento cuando la carga exige corrientes elevadas.

En el PNP, la resistencia de carga forma un divisor de tensión con la resistencia del emisor Re. El transistor compensa correctamente la tensión de salida mientras la carga no sea demasiado baja. Sin embargo, para impedancias muy pequeñas la corriente requerida aumenta y el transistor puede dejar de comportarse como seguidor ideal, pudiendo observarse que Veb deja de ser positiva e incluso puede hacerse negativa, indicando que el transistor ya no puede mantener el seguimiento bajo esas condiciones.

La simulación incluye además las curvas Vbe/Ic en ambos casos, donde se aprecia que el transistor trabaja fundamentalmente en región activa durante el funcionamiento normal del seguidor y permite visualizar cómo varía la corriente con la tensión base-emisor y con la carga conectada.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/3cb98021-501e-499e-9c54-3fdc41774b24">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT_seguidor_tensión_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29zalvgq)
<BR><BR>

## Regulación con Zener y transistor (seguidor de tensión)

En esta simulación se utiliza un diodo Zener como referencia de tensión junto con un transistor bipolar configurado en modo seguidor de tensión (colector común). El objetivo es obtener una salida regulada más estable y con mayor capacidad de corriente que la que proporcionaría un Zener por sí solo.

La tensión de entrada a regular es Vin, que puede seleccionarse mediante un conmutador. Puede elegirse una tensión continua ajustable entre 1 y 10v o bien una tensión continua en el mismo rango con un rizado (ripple) de aproximadamente 0.5v, simulando la salida típica de una fuente lineal tras la etapa de rectificación y filtrado.

El diodo Zener utilizado es de 5.6v. En la práctica, los diodos Zener comerciales se fabrican con valores discretos normalizados (por ejemplo 3.3v, 4.7v, 5.1v, 5.6v, 6.2v, etc.), por lo que el diseño del regulador debe adaptarse a estos valores disponibles.

Cuando Vin es suficientemente mayor que la tensión Zener, el diodo entra en conducción inversa y fija aproximadamente 5.6v en la base del transistor. Al estar el transistor en configuración seguidor de tensión, la salida resulta aproximadamente **Vout ≈ Vz − Vbe** lo que en este caso da una tensión de salida del orden de 4.9v (considerando una Vbe típica de unos 0.7v).

Si Vin es menor que la tensión necesaria para polarizar el Zener (más el margen requerido por el transistor), el Zener no conduce y el transistor no queda correctamente polarizado, por lo que el circuito deja de regular y la salida cae.

La simulación incluye una resistencia de carga ajustable que permite analizar el comportamiento del regulador frente a distintas demandas de corriente. El transistor es el encargado de suministrar la corriente a la carga, descargando al Zener de esa función y permitiendo entregar corrientes muy superiores a las que soportaría el Zener solo.

Se muestran gráficas en el dominio del tiempo de la tensión de entrada y de la tensión de salida, permitiendo comprobar cómo el conjunto Zener–transistor atenúa las variaciones debidas al rizado de la fuente. Además, se incorpora la curva Vce/Ic, donde puede observarse que el transistor trabaja en región activa durante el funcionamiento normal, condición necesaria para que el regulador mantenga su comportamiento lineal.

La simulación contempla tanto la versión con transistor NPN como con PNP. En la versión con PNP, al existir una resistencia en el emisor (Re), esta puede formar un divisor de tensión con la carga. Para cargas de baja impedancia, el transistor puede no compensar adecuadamente y la regulación se degrada, especialmente si la corriente exigida es elevada.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/a5e25154-4b33-4ca1-b49c-fb4650682747">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Regulación_con_zener_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/26xhqpts)
<BR><BR>

## Transistor bipolar para adaptación de niveles lógicos

Esta simulación muestra cómo utilizar un transistor bipolar NPN para adaptar niveles lógicos entre circuitos que operan a distintas tensiones, en este caso entre 3,3 V y 5 V, permitiendo la comunicación bidireccional.

El circuito aprovecha el comportamiento del transistor como elemento de conmutación y su capacidad para conducir corriente en uno u otro sentido según el estado de las señales. De este modo, una señal lógica procedente de un circuito a 3,3 V puede accionar correctamente un circuito a 5 V, y viceversa, sin someter a ninguno de los dos a tensiones fuera de su rango de funcionamiento.

La simulación permite observar cómo los niveles lógicos se traducen de un dominio de tensión al otro manteniendo la integridad de la señal, lo que resulta especialmente útil en la interconexión de microcontroladores y dispositivos digitales con distintas tensiones de alimentación.

<p align="center">
  <img width="400" src="https://github.com/user-attachments/assets/d87d46d0-0baf-4dac-9474-bcf38bf91a08">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20como%20adaptador%20de%20niveles%20logicos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/295achd2)
<BR><BR>

## Transistor bipolar en sus tres modos de configuración: EC, BC y CC

Esta simulación muestra un transistor bipolar NPN conectado en sus tres configuraciones clásicas: emisor común (EC), base común (BC) y colector común (CC), permitiendo comparar su comportamiento y sus aplicaciones más habituales.

En la configuración de emisor común (EC), el emisor se utiliza como referencia común para la entrada y la salida. Es la configuración más empleada, ya que proporciona amplificación de corriente y de tensión, además de una inversión de fase entre la señal de entrada y la de salida.

En la configuración de base común (BC), la base es el punto común entre entrada y salida. Esta configuración no invierte la señal y presenta una ganancia de tensión elevada, pero una ganancia de corriente cercana a la unidad. Se utiliza principalmente en aplicaciones de alta frecuencia debido a su buen comportamiento dinámico.

En la configuración de colector común (CC), también conocida como seguidor de emisor, el colector es el nodo común. En este caso no existe amplificación de tensión, pero sí una elevada ganancia de corriente y una baja impedancia de salida, lo que la hace adecuada para adaptación de impedancias.

La simulación permite observar las diferencias de ganancia, fase e impedancia entre las tres configuraciones y comprender por qué cada una se utiliza en aplicaciones distintas.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/4bd5c967-1ada-4ef7-b0d3-5f403d740a4a">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20tres%20modos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cu8prsm)
<BR><BR>

## Amplificador con transistor bipolar en emisor común

El amplificador con transistor bipolar en configuración de emisor común es uno de los circuitos clásicos de la electrónica analógica básica y constituye un ejemplo fundamental para entender cómo un transistor puede amplificar señales de pequeña amplitud.

En esta configuración, el transistor se polariza de forma que trabaje en su región activa, permitiendo que pequeñas variaciones de tensión en la base produzcan variaciones mayores de tensión en el colector. El circuito proporciona amplificación de tensión y de corriente, e introduce una inversión de fase entre la señal de entrada y la de salida.

El uso de condensadores de acoplo permite aislar las componentes de continua entre las distintas etapas del circuito, mientras que la red de resistencias fija el punto de trabajo del transistor, asegurando un funcionamiento estable. La resistencia de emisor contribuye a la estabilidad térmica y al control de la ganancia, y puede estar parcialmente desacoplada en alterna mediante un condensador.

<p align="center">
  <img width="500" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/3513ada0-4ccf-40d6-9495-117bb7a7d4f3">
</p>


En este ejemplo se dispone de la simulación del circuito, del montaje real sobre protoboard y del diseño completo del PCB, lo que permite recorrer todo el proceso habitual de diseño electrónico: análisis teórico, simulación, implementación práctica y fabricación de una placa de circuito impreso.

Este tipo de amplificador se utiliza como etapa de entrada o preamplificación en numerosos sistemas electrónicos, especialmente cuando se trabaja con señales de bajo nivel procedentes de sensores o fuentes analógicas.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/c3dd13f6-33cc-478a-a779-6291d412aa6c">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Amplificador_BJT_emisor_comun_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/26ymmt9a)
* Video explicativo [AQUÍ](https://youtu.be/Zix5Zpu6YnE)

### Montaje en protoboard

<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/ffbe7200-c3d9-41d3-bf33-90555ab9caf1">
</p>


### Listado de componentes

- Transistor bipolar NPN BC547 o similar
- 2 Condensador 100nF
- Condensador electrolítico 1uF
- Resistencia 1.5k
- Resistencia 220 ohm
- Resistencia 10 ohm
- Resistencia 100 ohm
<br>

### Diseño de PCB

En este caso hemos realizado el diseño del PCB con KiCad. 
<p align="center">
  <img width="600" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/aae3d7c8-8177-4946-8363-0d7146babd8a">
</p>

Puedes acceder a todos los ficheros del proyecto (Esquemático, PCB, BOM, Gerbers) [AQUÍ](https://github.com/aalonsopuig/KiCad_Ejemplos/tree/main/Amplificador%20de%20baja%20se%C3%B1al)<br>
<BR><BR>


## Amplificador en emisor común: respuesta en frecuencia

Partiendo del amplificador en emisor común explicado anteriormente, se modifica el diseño para obtener una respuesta más adecuada para señales de baja frecuencia. Se utiliza un transistor BC547 polarizado mediante divisor de tensión, con resistencia de emisor R<sub>E</sub> y un condensador de desacoplo C<sub>E</sub>.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/eb1243c5-ee7f-4ee0-8369-206cb8cd521f">
</p>

Los condensadores de entrada y salida permiten el acoplamiento de la señal bloqueando la componente continua, mientras que C<sub>E</sub> reduce la realimentación introducida por R<sub>E</sub> para la señal alterna, aumentando la ganancia. Se conecta a la salida una carga ficticia R5 de 10K.

La simulación AC permite obtener directamente el diagrama de Bode del circuito.

<p align="center">
  <img width="600" src="https://github.com/user-attachments/assets/385018e6-33ab-4cea-84ac-a421c537a507">
</p>

La ganancia (curva azul) se mantiene aproximadamente constante en la banda media, alrededor de `37.7 dB`. Las frecuencias de corte se determinan en los puntos donde la ganancia disminuye `3 dB` respecto a este valor (banda media: 18Hz-28MHz)

La simulación también muestra que el desfase entre entrada y salida (Curva roja) se aproxima a `180°` en la banda media, mientras que cerca de las frecuencias de corte los condensadores y las capacitancias internas del transistor introducen desfases adicionales.

* [Versión Kicad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Amplificador_BJT_emisor_comun_%5BKicad%5D)

<BR><BR>

## Interruptor crepuscular basado en transistor NPN

Un interruptor crepuscular es un circuito electrónico que activa o desactiva una carga en función del nivel de iluminación ambiental, encendiéndola cuando la luz disminuye y apagándola cuando la iluminación es suficiente.

Este circuito implementa un interruptor crepuscular sencillo utilizando un transistor bipolar NPN como elemento de control. Su función es activar una carga cuando el nivel de iluminación desciende por debajo de un determinado umbral.

El sensor de luz, junto con una resistencia fija, forma un divisor de tensión cuya salida se aplica a la base del transistor. Cuando la iluminación es alta, la tensión en la base permanece por debajo del umbral de conducción y el transistor se mantiene en corte. A medida que la luz disminuye, el valor de la resistencia del sensor aumenta y la tensión entregada por el divisor se eleva.

Cuando la tensión en la base supera aproximadamente los 700 mV, el transistor entra en conducción y se polariza, permitiendo el paso de corriente por el relé. El relé se activa y conmuta sus contactos, lo que permite controlar cargas de mayor potencia, como una lámpara de alumbrado.

<p align="center">
  <img width="640" src="https://github.com/user-attachments/assets/1a6a9211-a530-42f1-a185-b1a7a2d10597">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Interruptor%20crepuscular_bjt_rele%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28nma2nb)
* Vídeo explicativo corto [AQUÍ](https://youtube.com/shorts/VPzUTacD5W8?feature=share)
<BR><BR>

### Montaje en protoboard

El circuito se presenta tanto en simulación como en montaje real sobre protoboard, acompañado de su listado de componentes. Esto permite analizar su funcionamiento teórico, comprobarlo de forma práctica y entender el uso del transistor como interfaz entre un sensor analógico y una carga de mayor potencia.

Este tipo de interruptor se utiliza habitualmente en sistemas de encendido automático de iluminación y en aplicaciones de control dependientes de la luz ambiental.

<p align="center">
  <img width="500" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/06a6e48a-0cce-4f11-8452-5acc51d890a2">
</p>


### Listado de componentes

- Relé
- Potenciómetro 100k
- Fotorresistencia
- Resistencia 1k
- Transistor bipolar NPN BC547 o similar
- Diodo rectificador 1N4004
- Bombilla (o bien LED + Resistencia 1k para demostrador)
<BR><BR>

## Fuente de corriente constante con polarización de emisor

Cuando un transistor bipolar se polariza con una resistencia en el emisor y una tensión fija en la base, el conjunto se comporta como una fuente de corriente aproximadamente constante. La razón es que la tensión base-emisor del transistor se mantiene casi constante (del orden de 0,6–0,7 V). Si la tensión de base se fija en un valor Vbb, la tensión en el emisor queda aproximadamente en Vbb − Vbe, y la corriente de emisor viene determinada principalmente por la resistencia Re:

<p align="center">
  <strong>Ie ≈ (Vbb − Vbe) / Re</strong>
</p>

Como la corriente de colector Ic es prácticamente igual a la corriente de emisor, el transistor fuerza una corriente casi constante a través de la carga conectada al colector. El transistor ajusta automáticamente su tensión Vce para mantener esa corriente, siempre que disponga de margen suficiente de tensión. Este margen se conoce como tensión de cumplimiento (compliance voltage).

### Descripción de la simulación

La simulación está formada por un transistor NPN polarizado mediante una fuente de tensión Vbb ajustable conectada directamente a la base. El emisor se conecta a masa a través de una resistencia Re ajustable, que fija el valor de la corriente. En el colector se conecta una carga formada por cinco LEDs en serie.

Mediante un conmutador de cinco posiciones puede seleccionarse cuántos LEDs quedan activos en serie: uno, dos, tres, cuatro o cinco. Al aumentar el número de LEDs, aumenta la caída de tensión en la carga (los leds).

<p align="center">
  <img width="640" src="https://github.com/user-attachments/assets/6934c42e-6ac7-4cb3-8ae7-105893014af5">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT_fuente_corriente_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2cc8sm2f)

Lo que se observa es que, desde uno hasta cuatro LEDs, la corriente de colector Ic permanece prácticamente constante. El transistor compensa el aumento de la caída de tensión en la carga reduciendo su tensión Vce, manteniendo así la corriente fijada por Vbb y Re. En este rango, el transistor opera en región activa y actúa como una fuente de corriente constante.

Al activar el quinto LED, la suma de las caídas de tensión de la carga es tan alta que el transistor ya no dispone de suficiente margen para reducir más Vce. Al no poder compensar, el transistor sale de la región activa y la corriente Ic cae bruscamente. Este punto marca el límite de funcionamiento de la fuente de corriente y muestra claramente que la corriente solo se mantiene constante mientras Vce pueda ajustarse para absorber los cambios de carga.

Esta simulación permite entender de forma muy visual cómo la polarización por emisor convierte a un transistor bipolar en una fuente de corriente y cuál es el papel crítico de la tensión Vce disponible para que este comportamiento se mantenga.
<BR><BR>

## Alternancia de leds con dos transistores BJT

Esta simulación muestra un circuito que permite encender alternativamente dos LEDs utilizando dos transistores bipolares (Q1 y Q2), en función del nivel de una señal de control.

La señal aplicada al punto A puede seleccionarse mediante un conmutador, pudiendo proceder de un divisor de tensión ajustable o de un pulso lógico tipo TTL. En función del nivel de tensión en ese punto, el transistor Q1 entra en conducción (saturación) o permanece en corte. Cuando Q1 se satura, el LED L1 se enciende.

De forma complementaria, el transistor Q2 presenta un comportamiento inverso al de Q1. Cuando Q1 está en saturación, Q2 permanece en corte, y cuando Q1 está en corte, Q2 se activa, encendiendo el LED L2. Este comportamiento provoca una alternancia clara entre ambos LEDs, de modo que solo uno de ellos está encendido en cada instante.

El circuito puede utilizarse como indicador de umbral, permitiendo visualizar si una señal se encuentra por encima o por debajo de un nivel determinado. Asimismo, puede servir como base para aplicaciones muy sencillas de señalización, como una gestión elemental de semáforos o sistemas de indicación visual.

<p align="center">
  <img width="640" src="https://github.com/user-attachments/assets/d735e516-9228-47c1-b508-b7a959363ddd">
</p>

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT%20Leds%20alternos%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2a7ga3tt)
<BR><BR>

## Banco de pruebas de transistor bipolar

Esta simulación actúa como un banco de pruebas altamente configurable para el estudio del transistor bipolar NPN. Su objetivo no es mostrar un único circuito, sino permitir la exploración sistemática del comportamiento del transistor bajo distintas condiciones de polarización, excitación y carga, de forma similar a lo que se haría en un laboratorio real.
<BR><BR>

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/37bef07e-a30b-4a2b-b5be-1d59e8689886">
</p>

El elemento central de la simulación es un transistor NPN, alrededor del cual se pueden configurar múltiples bloques funcionales. En la entrada pueden seleccionarse distintas fuentes de señal: una fuente de corriente ajustable (I_in), una señal senoidal (Onda seno) de frecuencia ajustable (F_in), un barrido senoidal en frecuencia (AC 20Hz a 20kHz) y una señal cuadrada de frecuencia ajustable (F_in). Las señales senoidal y de barrido se acoplan a través de un condensador (Cin) ajustable, mientras que las otras fuentes se inyectan directamente.

La polarización del transistor se realiza mediante un divisor resistivo Rb1/Rb2, de resistencias ajustables. Este divisor puede activarse o desconectarse, lo que permite comparar situaciones de amplificación en región activa con aplicaciones de conmutación en corte y saturación. 

Antes de la base se incluye una resistencia (Rin) configurable, que permite simular desde entradas de baja impedancia hasta condiciones típicas de conmutación.

En el colector, mediante un conmutador, puede seleccionarse una carga resistiva (Rc) alimentada por una fuente de tensión ajustable (Vcc), o bien una carga inductiva (Relé) formada por la bobina de un relé con su correspondiente diodo de flyback. En este último caso, el relé permite accionar una carga de ejemplo, ilustrando el uso del transistor como elemento de conmutación para cargas inductivas.

El emisor se conecta a masa a través de una resistencia (Re) ajustable, en paralelo con un condensador de 1 µF, lo que permite estudiar el efecto de la realimentación en continua y el desacoplo en alterna.

La simulación ofrece múltiples puntos de salida: señal en el emisor (Out 3), señal en el colector (Out1) y señal en el colector (Out 2) acoplada mediante un condensador (Cout) configurable. Esto permite observar directamente el comportamiento del circuito en continua y en alterna.

Se incluyen medidas instantáneas de tensiones y corrientes en los terminales del transistor (Vbe, Vce, Vcb, Ib, Ic, Ie), así como gráficas en el dominio del tiempo. Además, se muestran aproximaciones a las curvas características de entrada (Vb/Ib) y de salida (Vc/Ic), lo que permite visualizar la recta de carga y el punto de funcionamiento Q.

Como complemento didáctico, la simulación incorpora un “NPN tester” integrado que, mediante leds, muestra si el transistor se encuentra en corte, en región activa o en saturación (Sat), proporcionando una referencia inmediata del estado de funcionamiento.

Con este entorno pueden estudiarse amplificadores en emisor común, circuitos de conmutación, seguidores de tensión y otros comportamientos derivados, convirtiendo la simulación en una herramienta especialmente útil para comprender de forma global el funcionamiento de los transistores bipolares en aplicaciones reales.

* [Versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/BJT_banco_pruebas_%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/27jc8ykx)
* Vídeo explicativo [AQUÍ](https://www.youtube.com/watch?v=Us1msHZIksM)
<BR><BR>

### Uso del Banco de pruebas

A continuación se proponen una serie de experimentos para utilizar este banco de pruebas de forma estructurada y comprender los conceptos fundamentales asociados al transistor bipolar.

#### 1. Visualización de las curvas características de salida

- Desactivar todas las fuentes de entrada, manteniendo únicamente activa la fuente de tensión del divisor resistivo (Fuente Tensión). Ajustar Rb1=1.5k y Rb2 a un valor aproximado de 200 ohmios. Colocar Rin, Rc y Re al mínimo (deslizadores completamente a la izquierda). Al quedar Re prácticamente nulo, se asegura que la tensión de colector coincide con Vce.

- En la gráfica “Curva de salida”, pulsar con el botón derecho y seleccionar “Escala máxima”. A continuación, mover lentamente el deslizador de Rc hacia la derecha, incrementando su valor. Para un valor de corriente de base Ib aproximadamente constante, al variar Rc se modifica Vce y se va trazando una de las curvas características de salida.

- Después, ajustar Rin unos 120 ohm para reducir Ib y repetir el movimiento de Rc de derecha a izquierda. Se trazará una segunda curva correspondiente a un valor menor de Ib. 

- Finalmente, ajustar Rin unos 400 ohm y repetir el proceso para obtener una tercera curva. Puede ir repitiéndose todo lo que se desee para ver las diferentes curvas

<p align="center">
  <img width="250" src="https://github.com/user-attachments/assets/dbb220e5-16ce-4d65-99d9-ebce4db71999">
</p>

Durante este experimento puede observarse en el *NPN Tester* cómo el transistor atraviesa las regiones de activo y saturación al desplazarse por las curvas.

#### 2. Visualización de la curva característica de entrada

- Ajustar Rc a un valor aproximado de 80 ohmios y colocar Rin y Re al mínimo. En la gráfica “Curva de entrada”, pulsar con el botón derecho del ratón y seleccionar “Escala máxima”.

- Mover lentamente el deslizador de Rb2 de derecha a izquierda y viceversa. Esto modifica la tensión en la base Vb y la corriente de base Ib, trazando la curva característica de entrada. Puede observarse cómo el transistor pasa por las regiones de corte, activa y saturación, reflejado también en el *NPN Tester*.

<p align="center">
  <img width="250" src="https://github.com/user-attachments/assets/b400ba22-13a0-40cc-9903-37083482627d">
</p>

#### 3. Visualización de la recta de carga

- Ajustar Rc a unos 250 ohmios, Re al mínimo y Rb2 a un valor aproximado de 140 ohmios. En la gráfica “Curva de salida”, seleccionar con botón derecho del ratón “Escala máxima”.

- Mover el deslizador de Rin de derecha a izquierda para variar la corriente de base Ib. Esta variación provoca cambios en Vce e Ic, generando la recta de carga sobre la gráfica de salida. Observar las regiones que pasa en *NPN Tester*

<p align="center">
  <img width="250" src="https://github.com/user-attachments/assets/17cca481-bfc2-46dc-a611-c9580feb6590">
</p>

#### 4. Visualización del punto Q

- Una vez trazada la recta de carga, mover lentamente el deslizador de Rin hasta situar el punto de funcionamiento aproximadamente en el centro de dicha recta. Ese punto corresponde al punto Q, que representa el punto de polarización adecuado para funcionamiento en amplificación lineal.

#### 5. Amplificador en emisor común (EC)

- Mantener la configuración obtenida en el experimento anterior y ajustar Rin =0, Re = 10 Ω. Al introducir esta resistencia, el punto de funcionamiento se desplazará ligeramente. Ajustar Rb2 para recolocar el punto Q aproximadamente en el centro de la recta de carga.

- Con el punto Q situado en esa posición, activar la fuente de señal senoidal (Onda seno) y configurar su frecuencia a unos 2,3 kHz (F_in). Las pequeñas variaciones introducidas en la tensión de base provocarán fluctuaciones en Vce, haciendo que el punto Q se desplace a lo largo de la recta de carga.

- Desactivar todas las salidas excepto Out 2. Puede observarse en la salida por colector acoplada (Out 2) que la señal aparece amplificada respecto a la señal de entrada, confirmando el funcionamiento del transistor como amplificador de pequeña señal. Observar que el *NPN Tester* muestra que siempre está en región activa.

#### 6. Conmutación

- Configurar el circuito con Re en su valor mínimo, Rc = 1 kΩ y Rin = 1 kΩ para limitar la corriente de entrada a la base. Desactivar todas las entradas excepto la señal “Cuadrada”.

- Desactivar las salidas Out 2 y Out 3 y dejar activada Out 1

- Observar las gráficas en el dominio del tiempo correspondientes a la señal de entrada cuadrada y a la salida por colector (Out 1). Ambas señales son cuadradas, pero aparecen desfasadas 180 grados, mostrando la inversión típica de la configuración en emisor común.

- El *NPN Tester* mostrará cómo este pasa repetidamente de corte a saturación, ilustrando su funcionamiento como conmutador digital.

#### 7. Control de una carga inductiva (relé)

- Manteniendo la configuración del experimento anterior, activar el conmutador “Rc o Relé” para sustituir la resistencia de colector por un relé.

- El relé comenzará a activarse y desactivarse siguiendo la señal cuadrada de entrada. El *NPN Tester* mostrará nuevamente el paso alternativo entre corte y saturación.

- Debe tenerse en cuenta que la simulación no considera el retardo mecánico del relé. En un sistema real, un relé no podría conmutar a una frecuencia de 1 kHz, pero la simulación permite visualizar el principio de control de cargas inductivas mediante un transistor.

#### 8. Modo seguidor de tensión

- Colocar el conmutador “Rc o Relé” en posición Rc. 

- Desactivar todas las salidas excepto Out 3

- Configurar Rin = 0, Rb2 = 500 ohmios, Rc = 0 y Re = 1 kΩ. 

- Dejar activa únicamente la entrada “Fuente de tensión” correspondiente al divisor de polarización.

- Variar Rb1 para modificar la relación del divisor de tensión de entrada y, por tanto, el valor de Vb. Observar cómo el voltaje de salida por el emisor (Out3) sigue al voltaje de base, cumpliéndose aproximadamente la relación Ve = Vb − Vbe.
