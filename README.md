Tres juegos sencillos con ESP32 y Wokwi

Descripción

Este repositorio contiene tres juegos sencillos desarrollados para una
placa ESP32 y simulados en Wokwi. El objetivo es aplicar
programación básica de microcontroladores, entradas digitales, salidas
digitales, temporización, generación de valores aleatorios y uso de
componentes electrónicos.

Juegos

1. Reacción rápida

El jugador debe esperar a que se encienda el LED rojo y presionar el
botón lo más rápido posible.

LED: GPIO 2

Botón: GPIO 4

Buzzer: GPIO 5

Objetivo: reaccionar en menos de 1 segundo.

Resultado: el monitor serial muestra el tiempo de reacción y el
buzzer indica si ganó o perdió.

2. Atrapa el botón

El objetivo es conseguir 10 puntos presionando el botón. Cada pulsación
detectada correctamente suma un punto.

LED: GPIO 2

Botón: GPIO 4

Buzzer: GPIO 5

Objetivo: llegar a 10 puntos.

Resultado: se muestra la puntuación y el tiempo empleado en el
monitor serial.

3. Memoria de luces

El ESP32 genera una secuencia aleatoria de tres luces. El jugador debe
repetirla usando un único botón. El número de pulsaciones representa el
color:

Una pulsación = LED rojo.

Dos pulsaciones = LED amarillo.

Tres pulsaciones = LED verde.

LED rojo: GPIO 2

LED amarillo: GPIO 18

LED verde: GPIO 19

Botón: GPIO 4

Buzzer: GPIO 5

Objetivo: repetir correctamente las tres posiciones de la
secuencia.

Estructura del repositorio

juegos_esp32_github/
├── 1_reaccion_rapida/
│   ├── sketch.ino
│   └── diagram.json
├── 2_atrapa_el_boton/
│   ├── sketch.ino
│   └── diagram.json
├── 3_memoria_leds/
│   ├── sketch.ino
│   └── diagram.json
├── informe_juegos_esp32.pdf
└── README.md

Funcionamiento general

Los tres proyectos utilizan el mismo principio básico: el ESP32 recibe
información mediante un pushbutton y controla LEDs y un buzzer como
salidas.

Se utiliza INPUT_PULLUP para el botón. Por esto, cuando el botón no
está presionado la lectura es HIGH y cuando se presiona pasa a LOW.

También se utiliza millis() en los juegos que necesitan medir tiempo y
tone() para generar sonidos con el buzzer.

Cómo abrir los juegos en Wokwi

Entrar a Wokwi.

Crear un proyecto nuevo de tipo ESP32 Arduino.

Abrir el archivo sketch.ino del juego correspondiente y copiar su
contenido.

Abrir diagram.json y copiar su contenido en el archivo del
diagrama.

Ejecutar la simulación con el botón de inicio.

Componentes utilizados

1 ESP32 DevKit

LEDs

Resistencias de 220 Ω

Pushbutton

Buzzer

Cables de conexión virtuales en Wokwi

Aprendizajes

Con estos juegos se practican:

Declaración de variables y constantes.

pinMode(), digitalRead() y digitalWrite().

Condicionales if y else.

Ciclos while y for.

Variables de tiempo con millis().

Generación de números aleatorios con random().

Comunicación mediante el monitor serial.

Diseño de circuitos digitales básicos.

Integración entre programación y electrónica.

Autor

Estudiante de 10.º grado
