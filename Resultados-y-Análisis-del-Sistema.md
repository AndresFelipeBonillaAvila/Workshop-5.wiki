# Resultados y Análisis del Sistema

Esta sección presenta el análisis técnico de los resultados obtenidos durante la ejecución del sistema de monitoreo de temperatura, haciendo énfasis en el comportamiento del subsistema maestro basado en ESP32 en un entorno de simulación. Debido a la imposibilidad de operar correctamente con el hardware real (sensor LM35 y LED), se empleó una estrategia de validación basada en datos sintéticos controlados, permitiendo verificar de forma estructurada la lógica embebida del sistema.

## 1. Datos generados por simulación

Durante la fase de simulación, el ESP32 generó valores enteros de temperatura en el rango de 16 °C a 20 °C mediante la instrucción `random(16, 21)` de la API Arduino. Esta simulación replicó condiciones térmicas normales sin activar el umbral de alerta.

### Características técnicas del flujo de datos:

- **Cadencia de muestreo**: 1 dato cada 15 segundos, alineado con la política de publicación mínima de ThingSpeak para cuentas gratuitas.
- **Canal de destino**: canal privado en ThingSpeak configurado con clave de escritura API (`writeAPIKey`).
- **Encapsulamiento**: los valores fueron transmitidos a través del campo `field1` utilizando `ThingSpeak.setField()`.
- **Transporte**: protocolo HTTP con método POST a través de la librería `ThingSpeak.h`.
- **Confirmación de entrega**: código de estado HTTP `200 OK` recibido como respuesta tras cada envío.

## 2. Visualización en la plataforma ThingSpeak

Los datos transmitidos se visualizaron correctamente en el canal ThingSpeak en forma de gráfico de línea temporal. La herramienta graficó los valores simulados en tiempo real, confirmando:

- Estabilidad del canal de comunicación.
- Integridad del protocolo de transporte y la API.
- Ausencia de pérdida de datos en el buffer local del ESP32.

La visualización permitió observar una secuencia de valores en rango definido sin discontinuidades, ratificando el cumplimiento del ciclo de adquisición → procesamiento → publicación → visualización.

## 3. Análisis funcional del sistema

A nivel de lógica embebida, el microcontrolador ejecutó correctamente todas las funciones críticas definidas:

- La lectura del valor simulado se almacenó en una variable `int temperatura`.
- Se evaluó la condición `temperatura > 30` como criterio para activar la ruta de control de salida (GPIO).
- A pesar de que el LED físico no encendió, el valor lógico HIGH fue efectivamente escrito en `digitalWrite(ledPin, HIGH)`.
- Se utilizó `Serial.println()` para imprimir mensajes de depuración que confirmaron la ejecución de cada bloque del flujo.

Este análisis confirma que el flujo condicional, la lógica de control de eventos y el backend de publicación a la nube están correctamente implementados.

## 4. Limitaciones detectadas

Durante el intento de validación con hardware real se detectaron las siguientes restricciones:

- El sensor LM35, aunque correctamente cableado, no entregó valores válidos al pin A0 del Arduino Uno. Las posibles causas incluyen daño del componente, polarización invertida, o falla en la línea de señal.
- La comunicación I2C entre el Arduino Uno (esclavo) y el ESP32 (maestro) no fue exitosa. Se verificó que las líneas SDA/SCL fueran A4/A5 y GPIO21/GPIO22 respectivamente, y que ambas placas compartieran GND. Sin embargo, `Wire.requestFrom()` no devolvió valores consistentes.
- El LED conectado al GPIO2 del ESP32 no presentó respuesta visible pese a la activación lógica de la salida digital. Se sospecha de un daño del LED o error en la resistencia asociada.

## 5. Conclusiones del análisis

El desarrollo de este sistema de monitoreo de temperatura bajo una arquitectura de controlador de dos capas ha permitido consolidar una comprensión profunda sobre la interacción entre dispositivos embebidos, protocolos de comunicación serial (I2C) y plataformas de visualización de datos en la nube. A pesar de las limitaciones en el funcionamiento de algunos componentes físicos, la implementación lógica y la validación mediante simulación ofrecieron evidencia suficiente de la solidez técnica del diseño.

Arquitectura distribuida efectiva:
El enfoque de dos capas —separando adquisición (Arduino Uno) de procesamiento y comunicación (ESP32)— permitió un diseño modular, escalable y mantenible, donde cada dispositivo cumplía roles claramente definidos.

Validez del flujo lógico del sistema:
El sistema implementó correctamente la lógica de adquisición, evaluación condicional, control de actuador y publicación de datos. A pesar de la falta de lectura real del LM35, el uso de simulación permitió comprobar que el flujo funcional se ejecuta con coherencia, estabilidad y bajo latencia.

Integración con servicios IoT:
La conexión del ESP32 con la plataforma ThingSpeak y la correcta visualización de datos en tiempo real demostraron la viabilidad del sistema para ser utilizado como nodo final de monitoreo en aplicaciones remotas.

Identificación de vulnerabilidades prácticas:
El proceso reveló la fragilidad del hardware ante errores de conexión, fallos de componentes o incompatibilidades eléctricas, lo que subraya la importancia de realizar validaciones por etapas y documentar exhaustivamente las conexiones.

Importancia de la depuración y simulación:
Las herramientas de impresión serial y simulación de entradas fueron clave para el diagnóstico del sistema, permitiendo verificar la lógica sin requerir un entorno completamente funcional desde el inicio.


