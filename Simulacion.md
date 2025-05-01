# Simulación de Datos en el ESP32 (Fase de Validación Funcional)

Durante la fase inicial de desarrollo del sistema de monitoreo de temperatura basado en arquitectura de dos capas, se implementó un mecanismo de simulación para validar el comportamiento funcional del controlador maestro (ESP32) sin depender de la adquisición real de datos mediante sensores físicos. Esta práctica permitió comprobar de forma autónoma el funcionamiento de los subsistemas de conectividad, lógica condicional, control de actuadores y transmisión de datos a la nube mediante ThingSpeak.

## Objetivos Técnicos de la Simulación

- Validar la conectividad WiFi utilizando `WiFi.begin()` y asegurar la reconexión persistente.
- Confirmar la correcta autenticación y formato del payload HTTP enviado mediante la API REST de ThingSpeak.
- Comprobar el cumplimiento del intervalo mínimo de publicación (15 segundos) requerido por cuentas gratuitas en ThingSpeak.
- Evaluar la lógica condicional embebida para activación del actuador (LED) en función de umbral térmico (30 °C).
- Confirmar la integración del flujo completo: generación → envío → respuesta del servidor → actualización visual en la nube.

## Fragmento de Código Simulado (ESP32)

Durante esta etapa, el ESP32 generó valores enteros pseudorrandomizados en el rango de 16 a 20 °C, simulando lecturas ambientales realistas:

![image](https://github.com/user-attachments/assets/7b384bcb-e315-4242-a1df-c1b9caa82712)

## Resultados de Validación

- **Integración completa verificada**: la API de ThingSpeak respondió consistentemente con código HTTP `200 OK` tras cada publicación.
- **Visualización en tiempo real**: los datos aleatorios se graficaron correctamente en la interfaz del canal.
- **Validación del control de eventos**: el LED se mantuvo apagado durante la simulación (rango ≤ 20 °C), cumpliendo con la lógica establecida.
- **Comportamiento estable del bucle**: no se detectaron desconexiones WiFi ni bloqueos durante sesiones prolongadas (>5 minutos).

## Transición hacia Lectura Real vía I2C

Una vez validada la estabilidad y funcionalidad completa del sistema bajo simulación, se reemplazó la línea `random(16, 21)` por la lectura real proveniente del Arduino Uno (esclavo I2C), usando `Wire.requestFrom()`. Dado que el mecanismo de envío a ThingSpeak y la lógica de procesamiento local ya estaban probados, esta transición fue completamente transparente a nivel estructural.

## Conclusión Técnica

La simulación de datos fue una herramienta esencial para la verificación temprana del comportamiento del sistema maestro, permitiendo evaluar:

- La integridad de la comunicación con la nube.
- La reactividad del ESP32 ante cambios en datos ambientales simulados.
- La modularidad del diseño, evidenciada en la fácil migración de valores ficticios a valores reales adquiridos por el sensor LM35 vía Arduino Uno.

Este enfoque iterativo refuerza las buenas prácticas en el desarrollo de sistemas IoT: separación de capas, validación incremental y acoplamiento débil entre adquisición, control y visualización.
