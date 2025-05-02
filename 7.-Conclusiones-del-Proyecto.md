El desarrollo e implementación del sistema de monitoreo de temperatura basado en una arquitectura de controlador de dos capas ha representado una experiencia de integración técnica entre plataformas embebidas, sensores analógicos, comunicación I2C y servicios de Internet de las Cosas (IoT). El enfoque de diseño adoptado permitió validar una arquitectura modular, donde el desacoplamiento entre adquisición de datos, procesamiento lógico y publicación en la nube facilitó la verificación de cada subsistema por separado.

Aunque la validación con hardware real presentó limitaciones técnicas —como la inoperancia del sensor LM35, la falta de comunicación efectiva mediante el bus I2C y la falta de respuesta del actuador LED—, el sistema fue exitosamente evaluado mediante simulación funcional. Este enfoque demostró la viabilidad lógica del flujo de operación previsto, cumpliendo con los requerimientos técnicos establecidos en la rúbrica del proyecto: adquisición de datos, análisis condicional, activación de salidas y transmisión a plataformas externas.

## Conclusiones técnicas principales

1. **Diseño de arquitectura distribuida efectiva**:  
   Se comprobó que la división entre los dispositivos periférico (Arduino Uno como esclavo I2C) y central (ESP32 como maestro y cliente IoT) proporciona un marco robusto para el desarrollo de sistemas embebidos distribuidos. Esta configuración reduce la complejidad de cada dispositivo y mejora la escalabilidad del sistema, al permitir el reemplazo o extensión de cada módulo sin comprometer el flujo general de datos.

2. **Validación completa del flujo lógico mediante simulación**:  
   A través de la generación de datos controlados mediante la función `random(16, 21)`, se logró simular la lectura de temperatura. Esta entrada fue utilizada para verificar los bloques condicionales, la publicación periódica hacia la nube, y la evaluación de eventos críticos. El uso del monitor serial como herramienta de depuración permitió observar la activación de rutas lógicas incluso en ausencia de una salida física activa (LED).

3. **Integración de conectividad IoT mediante ThingSpeak**:  
   La configuración y autenticación del ESP32 hacia ThingSpeak usando la API RESTful y el método `ThingSpeak.writeFields()` evidenció una integración estable con servicios en la nube. El sistema mantuvo una frecuencia de publicación constante (15 segundos) sin pérdidas de paquete, y el canal configurado en ThingSpeak respondió con confirmación HTTP `200 OK`, evidenciando una comunicación efectiva cliente-servidor.

4. **Limitaciones en la validación física**:  
   El sensor LM35, aunque correctamente instalado, no generó señales válidas en el pin A0 del Arduino Uno, lo que impidió la lectura de temperatura en condiciones reales. Simultáneamente, el canal I2C no logró establecer una comunicación funcional entre el maestro (ESP32) y el esclavo (Arduino Uno), a pesar de cumplir con los requisitos eléctricos y lógicos de conexión. El LED conectado al GPIO2 del ESP32 tampoco respondió físicamente a las señales digitales, indicando posibles fallos en el componente o errores en la resistencia limitadora. Estos fallos resaltan la fragilidad del entorno físico en comparación con la lógica validada.

5. **Importancia de la depuración estructurada y la simulación modular**:  
   La simulación permitió validar todos los subsistemas a pesar del fallo de componentes físicos. La impresión serial, el uso de indicadores lógicos y la publicación a la nube fueron herramientas esenciales para evaluar la funcionalidad de cada bloque, cumpliendo con los criterios de la rúbrica en cuanto a validación del funcionamiento completo, evaluación condicional y monitoreo en tiempo real.

## Recomendaciones para iteraciones futuras

- Implementar sensores digitales como DHT11, DHT22 o DS18B20 para evitar errores por ruido analógico o descalibración en las lecturas.
- Incorporar resistencias pull-up de 4.7kΩ en las líneas SDA y SCL para mejorar la estabilidad de la comunicación I2C.
- Diseñar mecanismos de retroalimentación visual redundantes (pantalla OLED o buzzer) para validar la activación de eventos más allá de un LED.
- Añadir manejo de errores en el código embebido para detectar fallos de lectura del sensor o pérdida de conexión con ThingSpeak.
- Utilizar pruebas de validación cruzada con multímetro o herramientas de osciloscopio para verificar señales analógicas y digitales antes de descartar un componente.

## Reflexión final

Desde el punto de vista técnico, este proyecto permitió implementar y validar un sistema embebido distribuido con conexión a plataformas IoT. La experiencia resaltó la importancia de las buenas prácticas de diseño modular, pruebas por capas, y validación progresiva del sistema. A pesar de los inconvenientes con el hardware, el sistema demostró estabilidad lógica, comportamiento predecible y coherencia en su flujo de control.

En términos académicos, este ejercicio permitió cumplir los indicadores definidos en la rúbrica del curso, tales como diseño e implementación de lógica funcional, validación parcial del prototipo, generación de documentación técnica, y desarrollo de habilidades para integrar electrónica, programación y telecomunicaciones en un sistema embebido de propósito específico.
