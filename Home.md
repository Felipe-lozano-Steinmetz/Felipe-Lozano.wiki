# Experiencia 2 ``Tópicos de la especialidad''

Nombre: Felipe Lozano Steinmetz.

Rut: 18.934.434-1

Fecha de entrega: Viernes, 11 de Octubre.

Grupo: L-1.




## I. Resumen
En este informe se presentan los circutidos y los programas realizados en la experiencia 2 de tópicos de la especialidad, además de responder a algunas preguntas de importancia para la asignatura, como por ejemplo qué es un led y cómo funciona. 



## II. Introducción
Un arduino es una plataforma de desarrollo basada en una placa electrónica de hardware libre que incorpora un microcontrolador re-programable y una serie de pines hembra, los que permiten establecer conexiones entre el microcontrolador y los diferentes sensores y actuadores de una manera muy sencilla (principalmente con cables dupont).



## III. Objetivos
1. Objetivo General

Familizar al alumno con la utilización de arduino y su respectiva programación.

2. Objetivo Específico

* Realizar un circuito en arduino que permita enceder un led.
* Realizar un circuito en arduino que permite encender un led utilizando una resistencia variable.
* Explicar como funcionan los programas realizados.


 
## IV. Equipos utilizados
* Arduino UNO.
* Protoboard de 400 puntos.
* Cables para arduino.
* Led.
* Resistencia.
* Potenciómetro.



## V. Metodología experimental
La experiencia consiste en la realización de dos circuitos utilizando un arduino UNO, en ambos circuitos se debe encender un led, pero para el primero se utilizó una resistencia constante y para el segundo caso se utilizó un potenciómetro. 

1. **Circuito 1:** Este circuito se realizó conectando mediante un cable el pin 13 a las conexiones positivas del protoboard y el output a las conexiones negativas del protoboard. Posteriormente, se conectó una resistencia eléctrica y un led, finalmente con otro cable se cerró el circuito. 

El programa utilizado para encender el led es el siguiente:

// the setup function runs once when you press reset or power the board

void setup() {

  // initialize digital pin LED_BUILTIN as an output.

  pinMode(13, OUTPUT);

}

// the loop function runs over and over again forever

void loop() {

  for (int i=1;i<10;i++) {

    digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)

    delay(100*i);                       // wait for a second

    digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW

    delay(100*i);    // wait for a second

}



A continuación se presenta una figura el circuito 1.

![Circuito 1](https://thumbs.subefotos.com/9152c7fc430f0a078e63147f02659282o.jpg)



2. **Circuito 2:** Este circuito se realizó conectando mediante un cable el pin 13 a las conexiones positivas del protoboard y el output a las conexiones negativas del protoboard. Posteriormente, se conectó una resistencia eléctrica, un led y un potenciómetro, finalmente con otro cable se cerró el circuito. Con el potenciómetro se podía variar la intensidad del led.

El programa utilizado es el siguiente:


// the setup function runs once when you press reset or power the board
void setup() {

  // initialize digital pin LED_BUILTIN as an output.

  pinMode(13, OUTPUT);

}

// the loop function runs over and over again forever

void loop() {

  for (int i=1;i<10;i++) {

    digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)

    delay(100*i);                       // wait for a second

    digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW

    _delay(100*i);    // wait for a second_

}

A continuación, se presenta una figura del circuito 2. 



![Circuito 2](https://thumbs.subefotos.com/c8589a8af98b465795103837f0819f7co.jpg)


## VI. Análisis de los programas
El análisis se dividirá en dos partes, ya que en la experiencia se realizarón 2 programas, uno con la finalidad de encender y apagar y led, mientras que el segundo cambia la duración de encendido del led.

1. **Programa 1:**

2. **Programa 2:** En el inicio del programa se puede apreciar como se le señala al arduino que entregue energía al pin 13, el cual fue la fuente de voltaje del led. Luego, se inició un ciclo for con el cual se hizo variar el tiempo de encendido del led, al ciclo for se le añadió un contador, el cual hace que cada vez que se encienda el led el valor de i aumente en 1, ese valor de i posteriormente se multiplica a 100, el cual es el tiempo del led en milisegundos, haciendo que este sea cada vez mayor hasta un máximo de i=10.

## VII. Preguntas
1. ¿Qué es un Led?

Es una fuente de luz constituida por un material semiconductor dotado de dos terminales. Se trata de un diodo de unión p-n, que emite luz cuando está activado. Consta principalmente de cuatro partes.
* Material emisor semiconductor, montado en un chip-reflector. Este material determina el color de la luz.
* Los postes conductores (cátodo y ánodo).
* El cable conductor que une los dos polos.
* Un lente que protege al material emisor del LED y determina el haz de la luz. Éstos poseen polaridad (siendo el ánodo el terminal positivo y el cátodo el terminal negativo), por lo que funcionan únicamente al ser polarizados en directo.

2. ¿Cómo funciona un led?

Cuando la electricidad pasa a través de un diodo, los átomos de uno de los materiales (contenido en un chip-reflector) son excitados a un mayor nivel. Los átomos en el primer material retienen mucha energía y requieren liberarla. Esta energía libera electrones al segundo material dentro del chip-reflector y, durante esta liberación, se produce la luz.

En otras palabras, la electroluminiscencia se da cuando, estimulados por un diferencial de voltaje, las cargas eléctricas negativas (electrones) y las cargas eléctricas positivas, al combinarse entre sí, dan como resultado la liberación de energía en forma de fotones.