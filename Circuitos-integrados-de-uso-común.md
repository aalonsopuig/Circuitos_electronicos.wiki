# NE555 como generador de onda cuadrada de frecuencia variable

La simulación siguiente muestra un circuito con NE555 en modo multivibrador astable para generación de una onda cuadrada de frecuencia variable en función del valor de Rv

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/NE555%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](http://tinyurl.com/ywoyldly)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/169bb07b-77a0-4587-abf6-9e4cf67d75b6)

***
# NE555 para control de velocidad en motor DC

Al enviar una señal PWM (Pulse Width Modulation) entre 0 y 5V a la puerta del MOSFET, lo hacemos saltar entre los modos de corte y saturación, haciendo de interruptor. Esto hace que al motor le llegue una señal PWM entre 0 y VCC. El efecto que tiene en el motor es similar a si recibiese una tensión continua de valor igual al valor eficaz de la señal PWM recibida. Por ello se controla su velocidad en función del DutyCycle. 
En la siguiente simulación se puede variar mediante potenciómetro tanto el duty cycle, como la frecuencia de la señal.

[Fichero versión Falstad](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/NE555%20frecuencia%20y%20pwm%20%5BFalstad%5D). Accede directamente a la simulación [AQUÍ](https://tinyurl.com/2x4rjrvs)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/3c541dc3-a158-430c-bb11-2c877ad91517)

También está disponible el diseño del PCB con KiCad [AQUÍ](https://github.com/aalonsopuig/Circuitos_electronicos/tree/main/Circuitos/NE555%20frecuencia%20y%20pwm%20%5BKicad%5D)

![image](https://github.com/aalonsopuig/Circuitos_electronicos/assets/57196844/3ebe2bf0-feb8-4fce-9dd4-3eb3f241ff4c)
