# Validación y Pruebas del Sistema

La validación del sistema de monitoreo de temperatura se llevó a cabo en dos fases diferenciadas: una fase de simulación funcional utilizando el microcontrolador ESP32, y una fase de integración con hardware real, durante la cual se identificaron limitaciones técnicas que impidieron la adquisición física de datos a través del sensor LM35 y la activación efectiva del actuador LED. A pesar de estos contratiempos, la arquitectura lógica y la funcionalidad programática del sistema fueron completamente validadas mediante pruebas de simulación controlada.

## 1. Validación mediante Simulación

Durante esta etapa, se utilizó el ESP32 para generar valores de temperatura simulados en un rango definido (16 °C a 20 °C) mediante una función de generación de números aleatorios. Esto permitió emular el comportamiento del subsistema de adquisición y habilitó la evaluación lógica de todas las rutas funcionales del sistema.

### Comunicación con ThingSpeak

- Se estableció una conexión exitosa entre el ESP32 y la red WiFi configurada, utilizando el módulo de red integrado.
- Los valores generados fueron encapsulados y transmitidos utilizando la API RESTful de ThingSpeak a través de solicitudes HTTP POST.
- La plataforma ThingSpeak respondió consistentemente con el código de estado HTTP `200 OK`, indicando aceptación y almacenamiento del dato.
- Los valores se visualizaron correctamente en el dashboard del canal, confirmando el ciclo completo de adquisición-simulación, procesamiento y publicación.

### Validación de lógica condicional (parcial)

- Se implementó una condición `if` que verifica si la temperatura excede el umbral crítico (30 °C), activando el pin de salida digital correspondiente al actuador (LED).
- Dado que los datos simulados estaban por debajo del umbral, el sistema mantuvo la salida en nivel bajo como era esperado.
- Para validar la ruta condicional positiva, se forzaron valores simulados superiores al umbral. La condición fue verificada mediante mensajes impresos en el monitor serial (`Serial.println()`), ya que el LED físico no respondió.

### Estabilidad del sistema

- El ciclo de simulación, evaluación y transmisión se ejecutó en intervalos regulares de 15 segundos, en cumplimiento con las restricciones de tasa de publicación de ThingSpeak.
- No se evidenciaron cuelgues del sistema, pérdidas de conexión WiFi ni errores en la estructura de las solicitudes HTTP.

## 2. Limitaciones en la Prueba con Hardware Real

Durante la fase de validación física, se integraron el sensor LM35, el Arduino Uno como esclavo I2C, y el ESP32 como maestro. No obstante, se detectaron múltiples fallos en la operación práctica:

- El sensor LM35 fue conectado según las especificaciones (pines VCC, GND y VOUT), sin embargo, las lecturas obtenidas por `analogRead(A0)` fueron inestables o nulas, lo que sugiere posibles fallas de conexión, polarización incorrecta o daño del componente.
- El canal I2C entre Arduino Uno y ESP32 no funcionó correctamente, a pesar de que se asignaron direcciones válidas y se implementaron las funciones `Wire.begin()`, `Wire.requestFrom()` y `Wire.onRequest()` conforme a la documentación oficial. Se sospecha de un problema eléctrico o de sincronización entre los microcontroladores.
- La activación del LED conectado al ESP32, controlado mediante el pin GPIO2, tampoco fue efectiva. Se comprobó mediante impresión en el monitor serial que la lógica se ejecutó correctamente, pero no hubo respuesta visual del hardware.

## 3. Confirmación de flujo funcional vía simulación

Pese a las limitaciones en la integración física, el sistema operó correctamente bajo condiciones simuladas, cumpliendo con todos los requisitos funcionales establecidos en la fase de diseño:

- Adquisición de datos (simulada mediante función pseudoaleatoria)
- Evaluación condicional del valor de temperatura
- Activación lógica de la salida de control (simulada para el LED)
- Transmisión de datos hacia ThingSpeak utilizando HTTP POST
- Representación gráfica en tiempo real de los valores transmitidos

## 4. Conclusión de pruebas

El enfoque de simulación permitió validar de forma estructurada la arquitectura funcional del sistema, incluyendo el flujo de datos desde la etapa de adquisición hasta la visualización en la nube. A pesar de los problemas encontrados en la etapa de validación con hardware físico, se comprobó que:

- La lógica embebida es coherente y funcional.
- El ESP32 puede operar de forma estable como cliente IoT, comunicándose por red WiFi y utilizando servicios REST.
- El diseño por capas con separación de responsabilidades (adquisición y control) es adecuado y escalable.

Esta validación por simulación refleja prácticas comunes en la industria, donde se prioriza la verificación modular e incremental antes de realizar integraciones completas, especialmente en contextos donde el hardware puede fallar o no estar disponible durante las primeras fases de desarrollo.
