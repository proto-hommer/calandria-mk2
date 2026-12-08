# Calandria MK2

Nodo [Meshtastic](https://meshtastic.org) de la familia Calandria, hecho con una **Seeed XIAO ESP32S3** y
el módulo **Wio-SX1262 for XIAO**, a batería 18650. Se usa con
[CalandriApp](https://github.com/proto-hommer/calandriapp).

> **Alpha.** Radio, batería, pantalla OLED, encoder y GPS andando en la placa. Sigue en desarrollo.

<p align="center">
  <img src="img/arranque.jpg" width="32%" alt="Pantalla de arranque con el logo de Calandria">
  <img src="img/inicio.jpg" width="32%" alt="Carátula de inicio con la hora y la batería">
  <img src="img/equipo.jpg" width="32%" alt="Carátula Equipo con batería, uso del canal y versión">
</p>
<p align="center">
  <img src="img/waypoints.jpg" width="32%" alt="Brújula hacia un waypoint, con distancia y rumbo">
  <img src="img/costado.jpg" width="32%" alt="Costado: los USB-C de la XIAO y del cargador, y el encoder">
  <img src="img/dorso.jpg" width="32%" alt="Dorso de la placa perforada con el cableado">
</p>

*powered by Meshtastic®*

## Grabar el firmware

Con el [Calandria Flasher](https://proto-hommer.github.io/calandria-flasher/), en Chrome o Edge, por el
USB-C **de la XIAO** (el del cargador TP4056 no pasa datos).

- **Actualizar** conserva el grupo, los canales y el nombre.
- **Instalación limpia** borra todo. Después se vuelve a cargar el grupo con el QR desde CalandriApp.

Antes de enchufarlo a la computadora: **antena LoRa puesta** y el **interruptor de la batería apagado**.
La XIAO tiene su propio cargador en los pads BAT, y con el interruptor prendido cargaría la celda por
fuera del TP4056.

## Hardware

| Pieza | Conexión |
|---|---|
| Seeed XIAO ESP32S3 | Placa principal |
| Wio-SX1262 for XIAO | Conector B2B (SPI en D8–D10, GPIO38–42) |
| Batería | 18650 → TP4056 con protección → interruptor → BAT+ de la XIAO |
| Medición de batería | Divisor 200 kΩ / 200 kΩ desde la salida del interruptor a D0 (GPIO1) |
| Encoder EC11 | A → D1 (GPIO2), B → D2 (GPIO3), pulsador → D3 (GPIO4), común a GND |
| OLED I2C 0,96" bicolor | SDA → D4 (GPIO5), SCL → D5 (GPIO6) |
| GPS NEO-6M | D6 (GPIO43) → RX del GPS, TX del GPS → D7 (GPIO44) |

El MK2 no tiene botón BOOT accesible: todo se maneja con el encoder.

### Batería

El firmware lee la tensión en GPIO1 y la multiplica por 2. Si el porcentaje no coincide con lo que mide
un tester en bornes de la celda, se corrige desde la app, sin recompilar:
en la configuración de energía (*Power*), el campo **ADC multiplier override** = `2 × V_tester / V_app`.

## Código fuente

El firmware es Meshtastic con una variante propia. El código está en
[proto-hommer/calandria-mk1-epaper](https://github.com/proto-hommer/calandria-mk1-epaper), rama
`calandria`, carpeta `variants/esp32s3/calandria_mk2/`. Cada release de este repo tiene el mismo tag en ese
repo, apuntando al commit exacto con el que se compiló.

Licencia GPL-3.0, como Meshtastic.
