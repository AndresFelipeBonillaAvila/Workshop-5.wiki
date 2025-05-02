## Introducción al sistema de monitoreo de temperatura basado en arquitectura de dos capas (2-Layer Controller)

El presente proyecto desarrolla la implementación de un sistema de monitoreo de temperatura utilizando una arquitectura de dos capas basada en comunicación I2C, orientada a su integración en ecosistemas de Internet de las Cosas (IoT). El diseño está conformado por dos microcontroladores que cumplen funciones diferenciadas de adquisición de datos y procesamiento lógico, optimizando así la distribución de tareas y la escalabilidad del sistema.

**Primera capa: Periférico (Esclavo I2C)**  
El periférico tiene como función principal la captura periódica de la temperatura ambiente mediante un sensor analógico **LM35**, conectado a un pin de entrada analógica del microcontrolador. El sensor **LM35** fue seleccionado debido a su alta precisión, facilidad de calibración, salida lineal proporcional a la temperatura en grados Celsius (**10 mV/°C**), y la ausencia de necesidad de compensación de offset, características que facilitan la conversión directa del voltaje a valores de temperatura, reduciendo errores de medición y simplificando el procesamiento.  
Cada segundo, el periférico adquiere la medición de voltaje, realiza la conversión a grados Celsius utilizando una simple relación de escala directa, y mantiene el dato disponible para transmitirlo al maestro a través del bus I2C. La comunicación I2C se establece utilizando una dirección única asignada al esclavo, garantizando la correcta identificación y sincronización en el bus.

![image](https://github.com/user-attachments/assets/01e907b6-8026-45f2-9e54-75749fd19717)


**Segunda capa: Controlador (Maestro I2C y Cliente IoT)**  
El controlador actúa como maestro del bus I2C, solicitando periódicamente la lectura de temperatura al periférico. Una vez recibida la medición, realiza un análisis lógico para determinar si la temperatura supera un umbral crítico predefinido de **30°C**. Si el valor supera dicho umbral, el sistema activa un actuador visual (LED) conectado a una salida digital del controlador, funcionando como alerta local inmediata ante condiciones térmicas anómalas.  
Paralelamente, el controlador establece una conexión WiFi para transmitir los datos de temperatura a la plataforma en la nube ThingSpeak, utilizando el protocolo HTTP y la API pública de la plataforma, lo que habilita la supervisión remota del sistema en tiempo real y el análisis histórico de tendencias.

![image](https://github.com/user-attachments/assets/1155ea14-d4b4-4aa7-a509-3a1e35ae706d)


**Razonamiento de diseño**  
La selección del sensor **LM35** frente a otras alternativas como el TMP36 se fundamenta en su mayor linealidad, su nulo requerimiento de compensaciones de voltaje para obtener lecturas directas en grados Celsius, y su mejor adaptabilidad en sistemas donde la simplicidad de procesamiento y la precisión de la medición son prioritarias.  
Además, el diseño modular del sistema, separando la adquisición de datos y el procesamiento de eventos, responde a principios de buenas prácticas en arquitecturas distribuidas de IoT, donde la eficiencia de comunicación, la separación de responsabilidades y la escalabilidad son componentes críticos para garantizar la confiabilidad y adaptabilidad del sistema.

---
