<p align="center"><img src="img/readme/banner.png" alt="Calandria MK2: OLED, LoRa, GPS, Meshtastic. Alpha" width="100%"/></p>

**Un nodo Meshtastic de mano con pantalla OLED, GPS y perilla, armado con una Seeed XIAO ESP32S3 y el
módulo LoRa Wio-SX1262, a batería 18650. Es el hermano del [MK1](https://github.com/proto-hommer/calandria-mk1-epaper)
y el complemento de hardware de [CalandriApp](https://github.com/proto-hommer/calandriapp).**

Versión [![Calandria MK2](https://img.shields.io/github/v/release/proto-hommer/calandria-mk2?include_prereleases&label=calandria%20mk2&color=ff7a2f)](https://github.com/proto-hommer/calandria-mk2/releases) (alpha) | Meshtastic 2.8.3 | *powered by Meshtastic®*

[![Grabar firmware](https://img.shields.io/badge/grabar-firmware-2ea44f)](https://proto-hommer.github.io/calandria-flasher/)
![Estado: alpha](https://img.shields.io/badge/estado-alpha-ff7a2f)

**¿Nuevo en esto?** Qué es LoRa, una red mesh y Meshtastic, y qué te hace falta, está explicado desde cero en
[Si recién llegás](https://github.com/proto-hommer/calandriapp#en-dos-minutos), en el repo de CalandriApp.

> [!WARNING]
> **Esto está en alpha.** La radio, la batería, la pantalla, la perilla y el GPS andan en la placa, pero
> cambia de una versión a otra y puede tener errores. Lo que sigue: medir la carga de la batería y una
> **carcasa impresa en 3D**.

<p align="center"><img src="img/mk1-mk2.jpg" alt="El MK2 y el MK1 epaper juntos, con sus antenas y el GPS" width="60%"/></p>
<p align="center"><i>El MK2 (izquierda) junto a su hermano, el MK1 epaper.</i></p>

<p align="center">
  <img src="img/arranque.jpg" alt="Pantalla de arranque con el logo de Calandria" width="32%"/>
  <img src="img/inicio.jpg" alt="Carátula de inicio con la hora y la batería" width="32%"/>
  <img src="img/equipo.jpg" alt="Carátula Equipo con batería, uso del canal y versión" width="32%"/>
</p>
<p align="center"><i>El arranque, la carátula de inicio con la hora y la carátula Equipo.</i></p>

* * *

<p><img src="img/readme/titulos/que-es-esto.png" alt="Qué es esto" width="100%"/></p>

Un nodo de bolsillo para la red Meshtastic: manda y recibe mensajes y posiciones por radio LoRa, sin
internet ni señal de celular. Se usa solo, con la perilla, o desde el celular con CalandriApp por Bluetooth.
Tiene su propio GPS, así que sabe dónde está aunque no tengas el celular a mano.

<p><img src="img/readme/titulos/s-las-caratulas.png" alt="Las carátulas" height="26"/></p>

La pantalla muestra una **carátula** por vez. Girando la perilla se pasa de una a otra; apretándola se
entra a sus opciones; apretándola largo se vuelve al inicio.

| Carátula | Qué muestra | Al apretar |
|---|---|---|
| **Calandria** | Hora, fecha y batería | — |
| **Mensajes** | Las conversaciones | Leer, responder con mensajes rápidos o escribir |
| **Nodos** | Los nodos de la red, con distancia y última vez | Ficha del nodo: mensaje directo, trazar ruta, ver en radar, favorito |
| **Radar** | Flecha y distancia al nodo más cercano, o al que elijas | Elegir otro nodo |
| **Waypoints** | Brújula hacia un waypoint, con distancia y rumbo | Elegir el waypoint |
| **GPS** | Satélites, altura y precisión | Mandar tu posición al chat o actualizarla en los mapas |
| **Equipo** | Batería, uso del canal y versión | Brillo, Bluetooth, menú de Meshtastic, reiniciar, apagar |

La brújula va siempre con el **norte arriba**: el MK2 no tiene magnetómetro y no sabe hacia dónde mirás.

<p align="center">
  <img src="img/waypoints.jpg" alt="Brújula hacia un waypoint, con distancia y rumbo" width="45%"/>
</p>

* * *

<p><img src="img/readme/titulos/grabar-el-firmware.png" alt="Grabar el firmware" width="100%"/></p>

Con el [Calandria Flasher](https://proto-hommer.github.io/calandria-flasher/), en Chrome o Edge, por el
USB-C **de la XIAO** (el del cargador TP4056 no pasa datos).

- **Actualizar** conserva el grupo, los canales y el nombre.
- **Instalación limpia** borra todo. Después se vuelve a cargar el grupo con el QR desde CalandriApp.

Antes de enchufarlo a la computadora: **antena LoRa puesta** y el **interruptor de la batería apagado**.
La XIAO tiene su propio cargador en los pads BAT, y con el interruptor prendido cargaría la celda por
fuera del TP4056.

* * *

<p><img src="img/readme/titulos/cableado.png" alt="Cableado" width="100%"/></p>

| Pieza | Conexión |
|---|---|
| Seeed XIAO ESP32S3 | Placa principal |
| Wio-SX1262 for XIAO | Conector B2B (SPI en D8–D10, GPIO38–42) |
| Batería | 18650 → TP4056 con protección → interruptor → BAT+ de la XIAO |
| Medición de batería | Divisor 200 kΩ / 200 kΩ desde la salida del interruptor a D0 (GPIO1) |
| Encoder EC11 | A → D1 (GPIO2), B → D2 (GPIO3), pulsador → D3 (GPIO4), común a GND |
| OLED I2C 0,96" bicolor | SDA → D4 (GPIO5), SCL → D5 (GPIO6) |
| GPS NEO-6M | D6 (GPIO43) → RX del GPS, TX del GPS → D7 (GPIO44) |

El MK2 no tiene botón BOOT accesible: todo se maneja con la perilla.

<p align="center">
  <img src="img/costado.jpg" alt="Costado: los USB-C de la XIAO y del cargador, y el encoder" width="45%"/>
  &nbsp;
  <img src="img/dorso.jpg" alt="Dorso de la placa perforada con el cableado" width="45%"/>
</p>
<p align="center"><i>Izquierda: los dos USB-C (la XIAO y el cargador) y la perilla. Derecha: el cableado en placa perforada.</i></p>

<p><img src="img/readme/titulos/s-bateria.png" alt="Batería" height="26"/></p>

El firmware lee la tensión en GPIO1 y la multiplica por 2. Si el porcentaje no coincide con lo que mide
un tester en bornes de la celda, se corrige desde la app, sin recompilar:
en la configuración de energía (*Power*), el campo **ADC multiplier override** = `2 × V_tester / V_app`.

* * *

<p><img src="img/readme/titulos/codigo-fuente.png" alt="Código fuente" width="100%"/></p>

El firmware es Meshtastic con una variante propia. El código está en
[proto-hommer/calandria-mk1-epaper](https://github.com/proto-hommer/calandria-mk1-epaper), rama
`calandria`, carpeta `variants/esp32s3/calandria_mk2/`. Cada release de este repo tiene el mismo tag en ese
repo, apuntando al commit exacto con el que se compiló.

Licencia GPL-3.0, como Meshtastic.
