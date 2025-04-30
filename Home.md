# Introducción

El presente proyecto propone el diseño, desarrollo e implementación de un sistema de monitoreo de temperatura distribuido, basado en una arquitectura modular de dos capas (2-Layer Controller), orientado a entornos de Internet de las Cosas (IoT) donde la eficiencia de adquisición, procesamiento local y publicación remota de datos es prioritaria. El sistema está enfocado en capturar la temperatura ambiente de forma periódica, procesar esa información bajo una lógica condicional embebida y comunicar los resultados tanto localmente (mediante activación de un LED) como remotamente (mediante transmisión a la nube usando la plataforma ThingSpeak).

La solución integra dos microcontroladores con responsabilidades diferenciadas:

- Un **Arduino Uno** como dispositivo esclavo responsable de la adquisición de temperatura usando un sensor LM35.
- Un **ESP32** como maestro, que solicita los datos por I2C, determina si la temperatura supera un umbral crítico (30 °C), activa un LED de alerta en caso necesario, y publica los datos vía WiFi en ThingSpeak utilizando la API REST con estructura JSON o formato x-www-form-urlencoded.

Durante el desarrollo se aplicó una metodología de validación progresiva. En la fase inicial, el ESP32 simuló los valores de temperatura para validar la lógica condicional, el control del LED y el mecanismo de publicación HTTP hacia ThingSpeak. Una vez validado el funcionamiento, se reemplazaron los valores simulados por lecturas reales obtenidas desde el Arduino, completando la integración física y lógica del sistema.

Este enfoque permite desacoplar funcionalmente las capas del sistema, facilita la escalabilidad (por ejemplo, integración de múltiples esclavos sensores), y establece una arquitectura sólida para sistemas de monitoreo ambiental conectados a la nube.

---

#Marco Teórico

## Internet de las Cosas (IoT)

El Internet de las Cosas (IoT) consiste en un ecosistema distribuido de nodos físicos interconectados que poseen capacidad de sensado, procesamiento y comunicación, orientado a la adquisición y explotación de datos ambientales o de sistemas físicos. Estos dispositivos recopilan información en tiempo real, pueden ejecutar lógicas embebidas de decisión y transmitir datos a servicios en la nube para análisis o visualización.

En este proyecto, el sistema IoT está compuesto por un esclavo que mide temperatura y un maestro que comunica el dato recolectado a la nube, permitiendo trazabilidad y monitoreo remoto continuo.

---

##  Arquitectura de Dos Capas (2-Layer Controller)

Una arquitectura de dos capas implementa una separación vertical de responsabilidades funcionales, alineando los principios de modularidad, mantenimiento y escalabilidad. En este proyecto:

- **Capa de adquisición (Arduino Uno):** captura analógica del dato físico (temperatura) y su preparación para transmisión digital vía I2C.
- **Capa de control y comunicación (ESP32):** aplica lógica de decisión (comparación con umbral), ejecuta acciones locales (LED), y publica los datos por HTTP en ThingSpeak.

Este enfoque modular permite encapsular responsabilidades y facilita la expansión futura.

---

##  Comunicación I2C

I2C (Inter-Integrated Circuit) es un bus síncrono maestro-esclavo que utiliza dos líneas:  
- `SDA` (datos)  
- `SCL` (reloj)

El ESP32 (maestro) solicita al Arduino Uno (esclavo, dirección `0x08`) el valor de temperatura mediante una transacción estructurada. El esclavo responde con un valor codificado como byte entero.

Características clave:

- Comunicación síncrona bidireccional
- Dirección de esclavo de 7 bits
- Multi-esclavo soportado
- Requiere resistencias pull-up

---

## Flujo Funcional entre Capas

1. Arduino adquiere temperatura desde el LM35 (ADC 10 bits).
2. Convierte el voltaje a grados Celsius.
3. Espera solicitud del maestro (ESP32).
4. Al recibir `requestEvent()`, responde con el valor entero.
5. ESP32 evalúa si la temperatura > 30 °C.
6. Si sí, activa el LED (GPIO2).
7. Luego publica el dato a ThingSpeak mediante HTTP POST.

---

##  Simulación de Datos

Durante el desarrollo, se simularon lecturas mediante `random(16, 21)` en el ESP32 para:

- Validar la lógica condicional local.
- Confirmar la estructura del payload para ThingSpeak.
- Evaluar el flujo de publicación HTTP.
- Asegurar la sincronización con el límite de 15 s por envío.

Una vez probado el sistema, se reemplazó la simulación por lecturas reales desde el Arduino.

---

##  Visualización en ThingSpeak

El ESP32 realiza solicitudes `HTTP POST` a ThingSpeak con:

- API Key del canal
- Valor de temperatura en el Field 1

**Frecuencia de actualización:** 1 cada 15 segundos (mínimo en cuentas gratuitas).  
**Visualización:** Gráfico de líneas en tiempo real y trazabilidad histórica (hasta 8000 puntos por canal).

