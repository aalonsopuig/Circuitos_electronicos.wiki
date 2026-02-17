Los amplificadores operacionales (opamp) son circuitos integrados analógicos diseñados para amplificar la diferencia de tensión entre dos entradas. Gracias a su elevada ganancia, alta impedancia de entrada y baja impedancia de salida, permiten implementar una gran variedad de funciones analógicas mediante el uso de componentes externos.
<BR><BR>
En esta página veremos algunas simulaciones y desarrollos que complementan el libro [Electrónica Analógica y Digital](https://github.com/aalonsopuig/Circuitos_electronicos/wiki)
<BR><BR>

## Comportamiento de un amplificador operacional en lazo abierto

La ganancia en lazo abierto de un amplificador operacional (AOL) es muy elevada, del orden de decenas o cientos de miles. Debido a ello, una diferencia de tensión extremadamente pequeña entre sus entradas (V+ − V−) es suficiente para provocar que la salida alcance rápidamente valores próximos a los de la alimentación, entrando en saturación.

<p align="center">
  <img width="300" src="https://github.com/user-attachments/assets/aac350db-2fa0-4fa4-9855-d8ce8d5b308d">
</p>

Esta simulación permite observar este comportamiento cuando el amplificador operacional trabaja en lazo abierto. La entrada inversora se conecta a masa, mientras que la entrada no inversora recibe una tensión ajustable en el rango de −1 mV a +1 mV.

Al no existir realimentación, el amplificador opera con su ganancia máxima. Como consecuencia, variaciones de entrada del orden de microvoltios o milivoltios producen cambios bruscos en la salida, que pasa casi instantáneamente al nivel alto o bajo de alimentación.

En la gráfica de salida puede apreciarse cómo, alrededor del punto de entrada cero, el operacional conmuta entre ambos estados de saturación con cambios mínimos en la tensión de entrada. Esta simulación ilustra por qué los amplificadores operacionales no se utilizan en lazo abierto para amplificación lineal y explica su uso habitual como comparadores o con realimentación negativa para controlar la ganancia.

<p align="center">
  <img width="500" src="https://github.com/user-attachments/assets/220c8488-baff-463c-899a-b42650587791">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp_lazo_abierto%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2653jty4)
<BR><BR>

## Comparador con amplificador operacional en lazo abierto

Esta simulación muestra el uso de un amplificador operacional en lazo abierto como comparador de tensión, comparando una señal triangular con un voltaje de referencia generado mediante un divisor resistivo. Se presentan dos casos: uno con un operacional ideal y otro con un operacional real (LM741), para poner de manifiesto las diferencias de comportamiento.

En ambos montajes, la señal de entrada es triangular, con un rango de 0 a 5 V y una frecuencia de 30 Hz. El amplificador operacional se alimenta con una única fuente de +5 V y masa.

En el caso del operacional ideal, cuando la señal triangular supera el voltaje de referencia la salida satura al nivel alto, y cuando cae por debajo satura al nivel bajo. El resultado es una señal cuadrada cuyos flancos coinciden exactamente con los instantes en los que la señal de entrada cruza el voltaje de referencia.

En el caso del operacional real (LM741), el comportamiento general es el mismo, pero se aprecian las limitaciones propias de un dispositivo no ideal. El nivel bajo de salida no alcanza 0 V, quedándose aproximadamente en 964 mV, y el nivel alto no llega al valor de alimentación, alcanzando alrededor de 4,88 V. Estas desviaciones reflejan que el LM741 no es un operacional rail-to-rail y que su salida no puede alcanzar exactamente los valores de las tensiones de alimentación.

<p align="center">
  <img width="800" src="https://github.com/user-attachments/assets/f1c71b1c-aafe-4cab-a837-687f470bc890">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp_lazo_abierto%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/22ywraed)
<BR><BR>

## Interruptor crepuscular basado en amplificador operacional

Esta simulación muestra dos implementaciones reales de un interruptor crepuscular, cuyo objetivo es activar o desactivar una luminaria en función del nivel de iluminación ambiente. En ambos casos se utiliza un fotorresistor (LDR) para detectar la luz, un amplificador operacional trabajando en lazo abierto como comparador, un transistor bipolar NPN como etapa de potencia y un relé que conmuta una carga conectada a la red de 220 V. El circuito permite ajustar el umbral de activación mediante un potenciómetro.

El principio de funcionamiento es común a ambos montajes. El LDR, junto con una resistencia fija, forma un divisor de tensión cuyo voltaje depende del nivel de luz incidente. Este voltaje variable se compara con un voltaje de referencia ajustable. Cuando la iluminación desciende por debajo del umbral establecido, la salida del amplificador operacional cambia de estado, polariza el transistor NPN y activa el relé. El relé, a su vez, enciende la luminaria. Cuando el nivel de luz es alto, el relé permanece desactivado. Un LED a la salida del operacional permite visualizar de forma directa cuándo el comparador se encuentra en estado activo.

### Caso 1: Uso de un LM324 con alimentación única

En la primera simulación se emplea un amplificador operacional LM324, que permite funcionar con alimentación simple y cuya salida puede acercarse mucho a masa. El operacional se alimenta entre un nivel positivo y GND, lo que simplifica notablemente el diseño. En este caso, la salida del comparador puede bajar prácticamente hasta 0 V cuando el nivel de luz es alto y subir a un valor cercano a la tensión de alimentación cuando la luz cae por debajo del umbral.

Gracias a estas características, la salida del LM324 puede atacar directamente la base del transistor NPN sin necesidad de circuitos adicionales de protección frente a tensiones negativas. El transistor trabaja en modo corte o saturación según el estado del comparador, activando o desactivando el relé de forma limpia. Esta configuración es especialmente adecuada para sistemas alimentados con una única fuente de tensión, como los habituales en electrónica de control y automatización básica.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/6d6387d2-fa2b-4230-a181-fc87c1e50131">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Interruptor%20crepuscular%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/279fu4fj)

### Caso 2: Uso de un TL081 con alimentación simétrica

En la segunda simulación se utiliza un amplificador operacional TL081, un dispositivo clásico que no es rail-to-rail y que requiere alimentación simétrica para un funcionamiento adecuado en este tipo de aplicación. En este caso, el operacional se alimenta con ±10 V. Cuando el nivel de iluminación baja por debajo del umbral, la salida del operacional satura hacia valores positivos, aproximadamente +10 V (teóricos). Cuando la iluminación es alta, la salida satura hacia valores negativos, alrededor de −10 V.

El LED conectado a la salida del operacional permite identificar fácilmente el estado en el que la salida es positiva. Para proteger la etapa de potencia, se incluye un diodo rectificador entre la salida del operacional y la base del transistor NPN. Este diodo bloquea los niveles negativos de tensión, evitando que el transistor reciba polarización inversa no deseada, y permite que solo los niveles positivos activen el relé.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/9cd34a33-6595-43bc-8e0a-e5254e0dadcc">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Interruptor%20crepuscular%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/25bo3azs)
* Video explicativo [AQUÍ](https://www.youtube.com/watch?v=5d5rFgjiSyg)

Circuito montado sobre protoboard:

<p align="center">
  <img width="700" src="https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/576fd8f1-308e-45b9-8179-6eadafb20e41">
</p>

**Listado de componentes**:
- Relé
- Potenciómetro 100k
- Fotorresistencia
- 3 Resistencia 10k
- LED
- Resistencia 330 ohm
- Transistor bipolar NPN BC547 o similar
- OpAmp TL081 o similar
- 2 Diodo rectificador 1N4004
- Bombilla (o bien LED + Resistencia 1k para demostrador)

<BR><BR>

## Amplificador no inversor basado en opamp

Amplificador no inversor basado en amplificador operacional

Esta simulación muestra el funcionamiento de un amplificador no inversor con amplificador operacional. La señal de entrada se aplica al terminal no inversor (+) y la ganancia del circuito se fija mediante una red de realimentación resistiva conectada al terminal inversor (−).

Al modificar el valor de la resistencia situada en la rama derecha del divisor de realimentación, se altera la ganancia del amplificador, que viene dada por la relación entre ambas resistencias. La simulación permite observar cómo la señal de salida mantiene la misma fase que la señal de entrada y cómo su amplitud aumenta o disminuye en función del valor de ganancia seleccionado.

<p align="center">
  <img width="500" src="https://github.com/user-attachments/assets/b6ab0e4d-60b8-4c57-85e0-94b4d2f51cfb">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp%20amplificador%20no%20inversor%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/279796bz)
* Video corto explicativo [AQUÍ](https://youtube.com/shorts/dUXMZ60-PEg)
<BR><BR>

## Acondicionamiento de señal para ADC: de −1…+1 V a 0…5 V (Sumador amplificador)

Esta simulación muestra un ejemplo de acondicionamiento de señal para adaptar una señal bipolar, comprendida entre −1 V y +1 V, al rango unipolar de entrada de un ADC de 0 a 5 V.

Para ello se utiliza un sumador basado en amplificador operacional. A la señal del sensor se le suma una tensión continua de referencia obtenida mediante un divisor resistivo, produciendo un desplazamiento de nivel que elimina la componente negativa y sitúa la señal en un rango positivo. A continuación, se ajusta la ganancia del amplificador para escalar la amplitud de la señal y obtener un rango final compatible con el ADC.

La simulación permite observar cómo el sumador desplaza y amplifica la señal, transformando una señal bipolar en una señal unipolar adecuada para ser digitalizada, ilustrando de forma práctica los conceptos de offset y escalado en acondicionamiento de señales.
<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/c2801036-ceac-49f6-88e4-4ab9d03112b3">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/22b8xlqo)
<BR><BR>

## Sumador no inversor con tres señales senoidales

Esta simulación muestra un sumador analógico basado en un amplificador operacional en configuración no inversora, utilizado para ilustrar el principio de síntesis de señales mediante la suma de armónicos. Se aplican tres señales senoidales de distinta frecuencia y amplitud: una señal fundamental de 1 kHz y 10 mV, y dos armónicos impares de orden superior, a 3 kHz con 3,3 mV y a 5 kHz con 2 mV. Las relaciones de frecuencia (1·f, 3·f y 5·f) y de amplitud se han elegido de forma aproximada a la serie de Fourier de una onda cuadrada.

Las tres señales se combinan inicialmente mediante una red de resistencias, donde puede observarse en el dominio del tiempo la señal resultante de la suma. Esta señal compuesta se aplica posteriormente al amplificador no inversor, que la amplifica manteniendo la fase y la relación entre sus componentes.

<p align="center">
  <img width="350" src="https://github.com/user-attachments/assets/f405ca07-b673-4135-b689-21d244c55621">
</p>

Como resultado, la señal de salida presenta una forma de onda que se aproxima a una señal cuadrada, demostrando que una onda cuadrada puede representarse como la suma de un número finito de armónicos senoidales impares con amplitudes decrecientes. La simulación permite comprobar de forma visual cómo la superposición de estas componentes genera una forma de onda compleja a partir de señales simples.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/3df1229d-6912-478a-b049-c538e21660ae">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp_sumador_amplificador_no_inversor%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/24chet8f)
<BR><BR>

## Acondicionamiento de señal para ADC: de 0.1-0.5 V a 0-5 V (Amplificador y restador)

Esta simulación muestra un ejemplo típico de acondicionamiento de señal para adaptar la salida de un sensor al rango de entrada de un conversor analógico-digital. El sensor proporciona una señal en el rango 0,1 a 0,5 V, insuficiente para aprovechar la resolución completa de un ADC de 0 a 5 V.

En una primera etapa, la señal del sensor se aplica a un amplificador no inversor, cuya ganancia se ajusta para transformar el rango 0,1–0,5 V en un rango aproximado de 1 a 5 V. De este modo se amplifica la señal manteniendo su forma y su polaridad.

En una segunda etapa, la señal amplificada se introduce en un amplificador diferencial (o restador). A una de sus entradas se aplica una tensión de referencia de 1 V obtenida mediante un divisor resistivo. El amplificador resta esta referencia a la señal, desplazando el rango de 1–5 V a 0–4 V. Finalmente, la ganancia del amplificador diferencial se ajusta para escalar este rango hasta 0–5 V.

El resultado es una señal de salida perfectamente adaptada al rango del ADC, maximizando su resolución efectiva.

<p align="center">
  <img width="700" src="https://github.com/user-attachments/assets/1f94ecdc-56e3-447e-a54b-1db41a944633">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/25jkptbm)
<BR><BR>

## Amplificador diferencial: rechazo de ruido en modo común

Esta simulación muestra la capacidad de un amplificador diferencial para amplificar una señal útil mientras rechaza el ruido que aparece de forma común en ambos conductores. El montaje reproduce una situación realista de transmisión de señales, en la que una fuente no comparte masa con el circuito receptor y la señal se ve afectada por interferencias externas.

La señal de entrada es una onda cuadrada de 0 a 3,3 V, no referenciada a la masa del circuito de alimentación del receptor. Durante su recorrido hasta las entradas del amplificador diferencial, se superpone un ruido en forma de pulsos de 300 Hz y amplitud ajustable, que se acopla de manera idéntica a ambos cables de la señal. Este ruido representa interferencias comunes inducidas por el entorno.

El amplificador diferencial toma ambas señales de entrada, amplifica la diferencia entre ellas y rechaza la componente común. Como resultado, a la salida se obtiene una señal de 0 a 5 V, adecuada para la adaptación de niveles lógicos, en la que el ruido común queda fuertemente atenuado.

La simulación permite desconectar la fuente de señal mediante un interruptor para observar únicamente el efecto del ruido común. En este caso puede apreciarse que el ruido no desaparece por completo en la salida, pero aparece con una amplitud muy reducida. Este comportamiento refleja el rechazo de modo común del amplificador diferencial, que en la práctica nunca es infinito. La relación entre la ganancia diferencial y la ganancia en modo común se conoce como CMRR (Common Mode Rejection Ratio), y determina hasta qué punto el circuito es capaz de suprimir interferencias comunes en ambas entradas.

Se muestran gráficas en el dominio del tiempo de la señal original, de la fuente de ruido, de las señales en ambos conductores y de la salida del amplificador, con indicación de valores máximos y mínimos. De este modo puede visualizarse claramente cómo el ruido se suma a la señal en las líneas de entrada y cómo se reduce de forma significativa tras el procesamiento diferencial.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/a92e957e-5a3d-412e-831b-6f869600570a">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp_amplificador_diferencial%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/274zbwl6)
<BR><BR>

## Acondicionamiento de niveles de un sensor

El amplificador operacional puede utilizarse, por ejemplo, para acondicionar la salida de un sensor y aprovechar al máximo la resolución del convertidor A/D. En este ejercicio se aborda este asunto con un simulador de circuitos.

Se desea utilizar un sensor de temperatura integrado para medir y registrar digitalmente la temperatura corporal. El sensor seleccionado es el LM035, que proporciona una salida lineal precalibrada de 10mV/ºC. La escala de interés para esta aplicación es de 30 a 45ºC, con una resolución mínima de 0.1 ºC. El convertidor A/D disponible es de 8 bits y tiene una escala de 0 a 5V. Se desea también disponer de un medio de calibración del sistema.

Esto implica que los valores (v1) de entrada al circuito acondicionador estarán entre 

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/6c864b51-2ac5-457d-9e74-24360ad99c1f)
 
Sin acondicionamiento, el convertidor daría únicamente una resolución de 1.9 ºC (ADC de 8 bits  resolución de 20mV). La diferencia en grados es 45º-30º=15º y en voltaje es 450mV-300mV=150mW. Es decir que si 150mW corresponden a 15º, 20mV corresponden a 2º que es la ma-yor resolución que podríamos tener. Por eso tenemos que amplificar. 
Si simplemente amplificamos por 11 la señal del sensor, obtendríamos 3.3V para 30º y 4.95V para 45º. Si llevamos esta señal a un ADC con una resolución de 20mV, la resolución que obtendríamos en grados centígrados sería de 0.18º por lo que no conseguimos la resolución solicitada de 0.1º
El modo de conseguir más resolución es desplazar el rango de entrada, restándole el valor más pequeño del rango, esto es 300mW con lo que la señal del sensor parará del rango 300-450mV al rango 0-150mV y luego multiplicar (amplificar) por 33,33 con lo que el rango de salida pasaría a ser 0-5V que es el rango máximo de entrada del ADC. Con esto pasamos a tener una resolución de 0.06º que es mejor que lo solicitado. Así se aprovecha mejor el rango del sensor y del ADC.

Abordaremos la solución utilizando varias perspectivas:

1. Circuito con un opamp en configuración con un amplificado inversor y un sumador amplificador inversor y potenciómetros de calibración.
2. Circuito con un opamp en configuración sumador amplificador inversor y potenciómetros de calibración.
3. Circuito con un opamp  en configuración sumador amplificador no inversor y potenciómetros de calibración.
4. Circuito con un opamp  en configuración restador amplificador no inversor fijo.

Las soluciones 3 y 4 son las más optimizadas, en un caso es calibrable y en el otro no.

<br><br>
**1. CIRCUITO CON UN OPAMP AMPLIFICADOR INVERSOR Y UN SUMADOR AMPLIFICADOR INVERSOR**
<br><br>

No podemos utilizar un circuito amplificador operacional inversor o no inversor simples, porque convertir de 300mV a 0V no sería una amplificación. Utilizamos para este caso un circuito sumador amplificador inversor, que es el que nos permitirá hacer ese salto de escala.

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/80a9eb6f-24e4-410e-bbb8-b4fa28a529e3)

Puesto que el amplificador es inversor, se necesita que el máximo de la escala de temperatura corresponda al mínimo de la escala del convertidor A/D y viceversa. Si además se determina que R1 = R2 = 10 kΩ, debe resolverse el siguiente sistema de ecuaciones:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/7f135353-152f-4987-8aa1-342e7fdb50d2)

Con Rf= 330 kΩ y v2 = - 450 mV se maximiza la escala digital para obtener 256 niveles del convertidor entre 30 y 45 ºC con una resolución de 0.059 ºC.


Los circuitos presentados en los párrafos anteriores también pueden combinarse para formar cualquier ecuación lineal. Esto puede ser útil para implantar en un instrumento un mecanismo adicional de calibración lineal en hardware.

En la figura siguiente se presenta como ejemplo un circuito de dos amplificadores operacionales con potenciómetros de ajuste, con los que puede efectuarse una calibración de 2 puntos. El potenciómetro P2 se utiliza para eliminar la desviación alrededor del cero, en tanto que el potenciómetro P1 se emplea para ajustar la sensibilidad del instrumento.
Dicha calibración se hace en dos pasos: 

1) Primero se fija el valor de V1 al valor mayor del sensor (en nuestro caso 450mV) y se va ajustando P2 hasta obtener 0v de salida
2) A continuación se establece el valor de V1 al valor menor del sensor (en nuestro caso 300mV) y se va ajustando P1 hasta obtener 5v a la salida.
Debe tenerse en cuenta que los valores están invertidos, esto es, se consigue un valor de cero para el mayor valor del sensor y un valor de 5v para el menor valor del sensor. Se deberá tener en cuenta esto en el procesamiento del dato leído por el ADC (_Analog to Digital converter_)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/0f1e69b6-6ff0-4f61-b7dd-31ff56bf7cee)

Un problema de este circuito es que, aunque hemos considerado un rango de interés de 300mV a 450mV, el rango real puede sobrepasar estos límites, por ejemplo si el sensor detecta menos de 36 grados o más de 45 grados, cosa que puede ocurrir perfectamente. En ese caso la salida del último opamp dará valores por encima de los 5v y menores de 0v (negativos), lo que podría dañar el ADC.

Podemos añadirle unas protecciones a la salida para asegurar niveles entre 0 y 5v (más/menos 400mA) utilizando diodos clamping Schottky y un zener para asegurar los 5v. Los operacionales estarían alimentados con +10v y -10v pero podrían utilizarse voltajes más bajos.

De este modo la respuesta resulta lineal en la zona especificada de operación, en ambos casos:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/5556d159-e25f-40cc-b925-462cffc76559)

_Nota: En la simulación hemos sustituido el sensor por un divisor de tensión para poder simular posibles valores._

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D) . Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ytpf6obj)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/d514e430-c99b-4674-ab67-06652501ce50)

<br><br>
**2. CIRCUITO CON UN OPAMP SUMADOR AMPLIFICADOR INVERSOR**
<br><br>

Tenemos también la opción de no utilizar el operacional de la izquierda, disponiendo del siguiente circuito:

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/yqpu5dq4)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/472c0849-165c-4c81-93d0-d558fab43fff)

<br><br>
**3. CIRCUITO CON UN OPAMP SUMADOR AMPLIFICADOR NO INVERSOR**
<br><br>

Otra opción es utilizar un sumador amplificador no inversor para conseguir rangos no cruzados, esto es que para los 300mV del sensor se obtengan 0V y para los 450mV se obtengan 5v. 
<br>
![image](https://github.com/user-attachments/assets/adac8171-1e9d-4740-a795-c05bc0071d5c)
<br>
El ajuste sería primero en P2 hasta obtener una tensión de -300mV, para que al sumarse a la del sensor (300mV) se obtenga 0V y por tanto la salida del op-Amp sea de aproximadamente ese valor. Después se establece la salida del sensor a 450mV y se ajusta P1 hasta obtener 5V a la salida.

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ynl24h2c)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/a83728f5-5c72-475b-b8d1-31c277f76d8c)


<br><br>
**4. CIRCUITO CON UN OPAMP RESTADOR AMPLIFICADOR NO INVERSOR**
<br><br>

Puesto que tenemos que hacer primero una resta y luego amplificar, utilizaremos para este caso un opamp en configuración restador amplificador no inversor, que nos permitirá hacer un salto de escala.<br>
![image](https://github.com/user-attachments/assets/7eedc342-6225-4527-8143-8b41c6a66bd2)
<br>
Puesto que el amplificador es no inversor, se necesita que el máximo de la escala de temperatura corresponda al máximo de la escala del convertidor A/D y viceversa. <br>
Para ello conectaríamos la salida del sensor en V2 y se utilizaría un divisor de tensión resistivo que nos permita entregar 300mV en V1 (el que resta). Posteriormente, como queremos amplificar aproximadamente por 33, establecemos R3 a 33 kΩ y R1 a 1 kΩ por lo que Vout=(Vsensor-300mV)x33<br>


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Acondicionamiento%20niveles%20opamp%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29gly23x)

![image](https://github.com/user-attachments/assets/2a266ff1-55c3-4957-987c-5bfadd5d43d8)

<BR><BR>

## Filtro Sallen Key

Un filtro de Sallen Key o célula de Sallen Key es un tipo de filtro electrónico activo particularmente valioso por su simplicidad.

El circuito produce un filtro de segundo orden usando dos resistencias, dos condensadores y un opamp. Para obtener un filtro de orden mayor se pueden poner en cascada varias etapas.

### Filtro de paso bajo

Ejemplo de filtro de paso bajo con frecuencia de corte 15.9kHz y Q=1/2:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/0933acbf-361f-4054-aa8f-a64d5dcce941)
<BR>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20Sallen%20Key%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/22x4berz)<BR>
En esta simulación se muestra una señal original a la que se añade una señal externa (ruido) de una frecuencia concreta. El filtro ha de eliminar esa señal indeseable. En este caso la frecuencia de corte es 250 Hz.
<BR>

![image](https://github.com/user-attachments/assets/720702bf-1093-4a0d-bfc6-0c8f1cc4a7f2)
<BR>
Como puede verse en la simulación, hay una pérdida en la amplitud de la señal a través de filtro, por lo que se puede compensar añadiéndole dos resistencias y por tanto haciendo que el opamp actúe en modo amplificador no inversor.
<BR>
* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20Sallen%20Key%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2c87hyjc)<BR>
<BR>

![image](https://github.com/user-attachments/assets/6cb9ded8-8e60-4595-93e5-2404fe33835a)

<BR>
### Filtro de paso alto

Ejemplo de filtro de paso alto, con una frecuencia de corte de 72Hz y Q=1/2:

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/f64e72d4-db11-431f-9ef6-b9c13bff2d07)


Simulando el filtro de paso alto obtenemos las gráficas de respuesta en frecuencia (azul) y desfase (azul punteada)

* [Versión LTSpice](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20Sallen%20Key%20%5BLTSpice%5D)


![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/f45db648-3ee3-4446-94f5-8b877e172a87)
<BR>
* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Filtro%20Sallen%20Key%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2akj7pvs)<BR>
En esta simulación se muestra una señal original a la que se añade una señal externa (ruido) de una frecuencia concreta. El filtro ha de eliminar esa señal indeseable.

![image](https://github.com/user-attachments/assets/e191d2ad-105d-40d4-8f96-5837bb63da3c)

<BR><BR>

## Opamp diferenciador

Este amplificador realiza la función opuesta al integrador, entregando un voltaje en su salida proporcional a la tasa de cambio de la señal de entrada. Es útil en aplicaciones donde se necesita obtener la derivada de una señal, como en el procesamiento de señales para detectar cambios rápidos en una entrada.


* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Opamp%20diferenciador%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2dpkymfc)


* Video corto explicativo [AQUÍ](https://youtube.com/shorts/r3NtjuxtpRM)

![image](https://github.com/user-attachments/assets/3a83f69f-42f4-445e-9d1c-1fc348d6e613)

<BR><BR>

## Comparador de voltaje

Los comparadores de voltaje usan la misma simbología que los OpAmps, pero están diseñados para comparar dos voltajes y cambiar rápidamente la salida según cuál sea mayor. La salida, normalmente en colector abierto, requiere una resistencia de pull-up para generar un pulso alto o bajo. Operan con alimentación única, siendo ideales para detección de umbrales.



* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Comparador%20de%20voltaje%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/28vbpst8)


* Video corto explicativo [AQUÍ](https://youtube.com/shorts/r_CNHODbbFg)

![image](https://github.com/user-attachments/assets/8dc5dd90-5f33-4a3c-90e5-8499a8823703)
<BR><BR>

## Generador de funciones analógico

Esta simulación muestra el funcionamiento de un generador de funciones analógico basado en amplificadores operacionales. El objetivo del circuito es generar distintas formas de onda periódicas a partir de una misma estructura, de forma similar a un generador de funciones clásico de laboratorio.

El circuito está formado por varias etapas con amplificadores operacionales ideales, alimentados con una fuente simétrica de ±12 V. En la primera etapa, el amplificador operacional se configura como oscilador, generando una señal cuadrada cuya frecuencia puede ajustarse mediante un potenciómetro. Este ajuste modifica la velocidad de carga y descarga del condensador asociado, permitiendo variar la frecuencia de las señales generadas.

La señal cuadrada se aplica a continuación a una etapa integradora, que convierte dicha señal en una onda triangular. Esta onda triangular se utiliza como entrada de una segunda etapa integradora, dando lugar a una señal sinusoidal aproximada. De este modo, el circuito proporciona simultáneamente tres formas de onda: cuadrada, triangular y sinusoidal.

La simulación permite observar en el dominio del tiempo las distintas señales generadas en cada etapa del circuito y analizar la relación entre ellas. Asimismo, es posible comprobar cómo el ajuste de la frecuencia en la primera etapa afecta de manera simultánea a todas las formas de onda, manteniendo su coherencia temporal. Este montaje ilustra de forma clara cómo, mediante el uso de integradores y comparadores, pueden generarse distintas formas de onda a partir de una señal básica.

<p align="center">
  <img width="850" src="https://github.com/user-attachments/assets/9885b687-8eab-4cf4-bfc4-b4a340a2f4d9">
</p>

* [Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/Generador_funciones%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/29u8obpo)

