# Montaje del Circuito

Esta sección documenta la arquitectura física y las conexiones eléctricas del sistema de monitoreo de temperatura implementado con una estructura de dos capas. El montaje integra un sensor LM35 conectado al Arduino Uno (esclavo I2C) y un ESP32 (maestro I2C) encargado del control lógico, visualización local mediante un LED y transmisión remota de datos a la nube a través de WiFi.

## Componentes Utilizados

- 1 × ESP32 DevKit v1
- 1 × Arduino Uno R3
- 1 × Sensor de temperatura LM35
- 1 × LED
- 1 × Resistencia de 220 Ω (serie con el LED)
- Cables jumper macho-macho
- Protoboard

## Tabla de Conexiones

### Sensor LM35 → Arduino Uno

| Pin LM35 | Función       | Conectado a...           |
|----------|----------------|--------------------------|
| 1        | VCC (+5V)      | Pin 5V del Arduino Uno   |
| 2        | VOUT (Señal)   | Pin A0 del Arduino Uno   |
| 3        | GND            | Pin GND del Arduino Uno  |

> ⚠️ El sensor LM35 debe colocarse verticalmente sobre el canal central de la protoboard, con la parte plana mirando hacia el usuario. Esta orientación asegura el orden correcto de pines: VCC (izquierda), VOUT (centro), GND (derecha).

### LED → ESP32

| Terminal LED | Conectado a...                 |
|--------------|---------------------------------|
| Ánodo        | GPIO2 del ESP32                 |
| Cátodo       | Resistencia de 220 Ω → GND ESP32 |

> El ánodo (pierna larga) se conecta directamente a la salida digital. El cátodo pasa por la resistencia limitadora hacia tierra para proteger el componente de sobrecorriente.

### I2C: Comunicación entre Arduino Uno y ESP32

| Arduino Uno | ESP32        | Línea I2C    | Función           |
|-------------|--------------|--------------|--------------------|
| A4          | GPIO21       | SDA          | Datos              |
| A5          | GPIO22       | SCL          | Reloj              |
| GND         | GND          | —            | Referencia común   |

> La línea I2C requiere una conexión de tierra compartida entre ambos dispositivos para asegurar niveles lógicos compatibles.

## Descripción del Ensamblaje

1. Se insertó el LM35 en el canal central de la protoboard con las patas separadas en columnas distintas.
2. Los pines del sensor fueron conectados al Arduino Uno: alimentación (+5V), tierra (GND), y señal analógica (A0).
3. Se instaló un LED en la protoboard, conectando su ánodo al GPIO2 del ESP32 y su cátodo a una resistencia de 220 Ω, la cual se conecta finalmente a GND.
4. Se estableció la interconexión I2C entre el Arduino Uno y el ESP32 utilizando jumpers para SDA y SCL.
5. Tanto el Arduino Uno como el ESP32 se alimentaron a través de sus respectivos puertos USB desde el computador anfitrión.

## Consideraciones Técnicas

- El ESP32 se inicializó como maestro I2C mediante `Wire.begin(GPIO21, GPIO22)`.
- El Arduino Uno se configuró como esclavo I2C utilizando `Wire.begin(0x08)`.
- Se empleó una resistencia de 220 Ω en serie con el LED para limitar la corriente a aproximadamente 15–20 mA, dentro del rango seguro del pin GPIO del ESP32.
- La conexión de tierra entre ambos microcontroladores es obligatoria para el correcto funcionamiento del bus I2C y del sistema en general.

---

Este montaje constituye la base física sobre la cual se implementó la lógica secuencial de adquisición de temperatura, evaluación condicional y visualización local y remota, cumpliendo con los requerimientos funcionales del sistema propuesto dentro del contexto del Internet de las Cosas (IoT).
