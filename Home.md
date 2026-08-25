# Descripción General del Proyecto: Smartwatch basado en ESP32
## 1. Contexto y Objetivo Principal

* El proyecto consiste en el análisis y desarrollo de un sistema embebido tipo wearable (reloj inteligente) de código abierto, estructurado alrededor de la arquitectura del procesador ESP32 de Espressif.

* A diferencia de otras plataformas propietarias, este enfoque prioriza la modularidad, el uso de componentes de alta disponibilidad en el mercado y la capacidad de expansión de memoria física.

* El objetivo técnico es lograr la integración conjunta de adquisición de señales biomédicas (PPG), sensores inerciales de movimiento y periféricos multimedia, manteniendo una gestión de energía eficiente mediante modos de suspensión (Deep Sleep).

## 2. Arquitectura de Procesamiento y Memoria

* Núcleo de Procesamiento (MCU): El sistema está gobernado por el módulo pre-fabricado TTGO Micro-32 V2.0, el cual encapsula el chip ESP32, ofreciendo alta potencia de cálculo de doble núcleo junto con conectividad nativa Wi-Fi y Bluetooth en un formato extremadamente reducido.

* Expansión de Memoria RAM y ROM: Para soportar una interfaz gráfica compleja, menús intuitivos y almacenamiento prolongado de datos médicos (registros de frecuencia cardíaca), la placa integra un chip de memoria PSRAM externa (IPS6404L). Además, cuenta con un módulo de tarjeta Micro SD física, crucial para el registro de datos crudos (datalogging) en la investigación.

* Interfaz Visual: Utiliza una pantalla TFT IPS de 1.69 pulgadas con una resolución de 280x240 píxeles, operada a través del controlador de alta velocidad ST7789V.

## 3. Sistema de Sensores y Adquisición Biomédica

* Sensor de Frecuencia Cardíaca (PPG): Emplea el biosensor óptico MAX30102, un módulo integrado de oximetría de pulso (SpO2) y monitor de ritmo cardíaco. Para garantizar mediciones sin ruido eléctrico, este sensor se alimenta mediante un regulador lineal (LDO) independiente y dedicado de 1.8V (XC6202P182MR).

* Sistema Inercial y Auto-Despertar (IMU): Integra un acelerómetro de 6 ejes MPU6050. Su diseño arquitectónico conecta el pin de interrupción del sensor directamente al pin GPIO14 del ESP32, permitiendo que un simple giro de muñeca despierte al procesador de su modo Deep Sleep para ahorrar batería.

* Navegación y Entorno: El hardware se complementa con un magnetómetro digital (HMC5883L o LSM303DLHC) para implementar funciones de brújula espacial, y un sensor de luz ambiental (BH1750FVI) que ajusta el brillo de la pantalla dinámicamente según la iluminación externa.

## 4. Gestión de Energía y Programación (Power Management)

* Regulación Principal (LDO): Para reducir el voltaje de la batería Li-ion al nivel lógico de 3.3V que requiere el ESP32, se utiliza el regulador ultracompacto NCP167AMX330TBG (de 1x1 mm), capaz de suministrar hasta 700 mA para manejar los picos de transmisión del Wi-Fi.

* Protección Activa de la Batería: Incorpora el IC cargador MCP7383 para celdas de 3.7V. La seguridad está garantizada por un circuito de protección de hardware basado en el integrado DW01 y un transistor MOSFET (FS8205A), los cuales cortan la energía automáticamente para evitar descargas profundas o cortocircuitos.

* Interfaz de Depuración (USB a UART): A diferencia de otros prototipos que requieren programadores externos, este reloj incluye un chip CP2102N y un circuito de Auto-Reset con transistores NPN (S8050). Esto permite flashear el firmware e imprimir variables de depuración directamente conectando un cable Micro-USB estándar.Welcome to the RelojSMARTWATCH wiki!
