# Supervisión de Paramentos Verticales (SPV)

**Sistemas Basados en Computador (SBC) · Grado en Ingeniería de Computadores**  
ETSI Sistemas Informáticos · Universidad Politécnica de Madrid

> Ejemplo de README elaborado a partir de la memoria y la presentación del grupo. Borrador pendiente de contraste con el código fuente y de validación por el equipo.

## 1. Identificación del grupo

- **Identificador:** SBC25M02
- **Curso académico:** 2025/2026
- **Repositorio:** [esp32-environmental-monitoring](https://github.com/leonidasdev/esp32-environmental-monitoring)
- **Sitio del grupo:** [SharePoint SBC25M02](https://upm365.sharepoint.com/sites/SBC25M02)

| Miembro | Nombre y apellidos |
| --- | --- |
| 1 | Andrei Daniel Cazacu |
| 2 | Leonardo Chen Jin |
| 3 | Gabriel Gutiérrez Fuentes |
| 4 | Santiago Marián Molina |

## 2. Objetivo del proyecto

Desarrollar una red de nodos de monitorización ambiental que permita estudiar el efecto de los bosques urbanos sobre los edificios. Los dispositivos se podrían instalar en interiores y exteriores, a diferentes alturas y orientaciones, para medir temperatura, humedad, calidad del aire (indicador de CO₂), luminosidad y ruido.

La entrega contempla dos dispositivos basados en ESP32: un nodo sensor y un gateway. El gateway recibe las lecturas y las envía a ThingsBoard para visualizarlas y generar alertas; también se ofrece interacción mediante Telegram. El diseño se plantea como escalable para un futuro despliegue en el Campus Sur de la UPM.

## 3. Prototipo final

![Montaje real del prototipo sobre protoboard](docs/img/prototipo.jpg)

*Fotografía del montaje incluida en la memoria del proyecto (p. 2).*

## 4. Lista de componentes (Bill of Materials, BOM)

| Ref. | Componente / modelo | Cantidad total | Función |
| --- | --- | ---: | --- |
| U1–U2 | ESP32-WROOM-32 | 2 | Procesamiento y comunicaciones |
| S1–S2 | Pmod HYGRO (HDC1080) | 2 | Temperatura y humedad (I²C) |
| S3–S4 | Digilent Pmod AQS (410-386) | 2 | Calidad del aire / indicador de CO₂ (I²C) |
| S5–S6 | Pmod MIC3 | 2 | Ruido ambiental (SPI) |
| S7–S8 | Pmod ALS | 2 | Luminosidad (SPI) |
| M1–M2 | Protoboard | 2 | Montaje y conexiones |
| M3 | Cables Dupont macho-macho | No indicada | Interconexión |

Los componentes figuran en el inventario de la asignatura. La alimentación externa, las cantidades de cables y las hojas de datos quedan pendientes de documentar. La presentación contiene una errata al repetir Pmod HYGRO en la fila de CO₂: se ha utilizado el modelo Pmod AQS que figura en la BOM y en el esquema de la memoria. Queda por confirmar en el código la naturaleza exacta del valor de CO₂ reportado y su conversión.

## 5. Arquitectura del sistema (SysML)

### 5.1. Diagrama de componentes

![Diagrama conceptual de definición de bloques](docs/img/sysml-bdd.svg)

*Propuesta de BDD con notación de bloques SysML, derivada de la memoria y la presentación. No es un modelo SysML original del grupo ni ha sido validado en una herramienta de modelado SysML.*

- [Fuente editable del dibujo (Graphviz DOT)](docs/sysml-bdd.dot). Pendiente: modelo SysML nativo e IBD con puertos y flujos.
- **Nodo sensor:** adquisición, almacenamiento temporal y envío de lecturas al gateway mediante la red ESP-NOW.
- **Gateway:** adquisición propia, recepción de lecturas, conexión Wi-Fi a Internet y comunicación con ThingsBoard mediante MQTT.
- **ThingsBoard:** telemetría, visualización, reglas y alarmas; integración con Telegram.
- **Telegram:** notificaciones y consulta de la última telemetría de un dispositivo.

Según la presentación, el ULP realiza lecturas cada 10 segundos y el nodo transmite lotes aproximadamente cada minuto. El búfer RTC almacena hasta 350 lecturas (unos 58 minutos de muestreo sin conexión). El sistema asigna marcas temporales Unix a las lecturas y usa sincronización NTP.

## 6. Diseño electrónico y conexiones

### 6.1. Circuito esquemático

![Esquema de conexiones ESP32 y módulos Pmod](docs/img/esquema.png)

- **Herramienta:** Cirkit Designer IDE (memoria, p. 4).
- **Proyecto editable:** pendiente de incorporar.

El circuito combina dos sensores I²C y dos SPI, alimentados a 3,3 V según el dibujo. Los sensores SPI comparten reloj y línea de datos de salida, con una selección independiente para cada uno.

### 6.2. Pinout de conexiones

| Pin ESP32 | Componente(s) | Pin periférico | Señal / función |
| --- | --- | --- | --- |
| GPIO32 | Pmod AQS, Pmod HYGRO | SCL | I²C: reloj |
| GPIO33 | Pmod AQS, Pmod HYGRO | SDA | I²C: datos |
| GPIO25 | Pmod MIC3, Pmod ALS | SCK | SPI: reloj |
| GPIO26 | Pmod MIC3, Pmod ALS | MISO / SDO | SPI: datos hacia ESP32 |
| GPIO13 | Pmod MIC3 | SS | Selección del micrófono |
| GPIO14 | Pmod ALS | CS | Selección del sensor de luz |
| 3V3 | Todos los Pmod | VCC | Alimentación 3,3 V |
| GND | Todos los Pmod | GND | Masa común |
| GND | Pmod AQS | W/R | Conexión a masa según el esquema |

GPIO32 y GPIO33 se indican explícitamente en la memoria (p. 5). El resto se ha transcrito del esquema electrónico (p. 4 y diapositiva 7). Es necesario contrastar todo el pinout, la configuración de los puentes del AQS y las conexiones de la cadena I²C con el firmware y el montaje real antes de reproducir el circuito.

## 7. Casos de uso y vídeos demostrativos

**[Vídeo general del proyecto en SharePoint](https://upm365.sharepoint.com/:v:/s/SBC25M02/IQAL5uSFyIjdT7-Fa2EB3m3uASj1YkSsfcDFw9BjXefgryU?e=B9o63v)**

La memoria aporta un vídeo general. Los siguientes casos se han formulado a partir de las funciones documentadas; falta comprobar el vídeo, asignar marcas temporales y registrar el resultado de cada prueba.

| ID | Caso de uso | Acción del usuario o evento | Resultado esperado | Vídeo / minuto |
| --- | --- | --- | --- | --- |
| CU-01 | Configurar un dispositivo | Conectarse al AP y seleccionar nombre y rol | Se guardan los parámetros y se inicia con el rol elegido | Pendiente |
| CU-02 | Recoger y enviar telemetría | El nodo realiza lecturas y las envía al gateway | Las lecturas llegan a ThingsBoard con fecha y dispositivo | Pendiente |
| CU-03 | Consultar datos ambientales | Abrir el panel del nodo | Se visualizan valores actuales e históricos | Pendiente |
| CU-04 | Recibir una alerta | Se supera una condición de alarma de calidad del aire | ThingsBoard genera una alarma y Telegram notifica al usuario | Pendiente |
| CU-05 | Consultar un nodo por Telegram | Enviar `/info <deviceName>` | El bot devuelve la última telemetría disponible | Pendiente |
| CU-06 | Actualizar el firmware | Publicar una nueva versión de firmware | El gateway detecta la actualización y la aplica | Pendiente |
| CU-07 | Ahorrar energía y almacenar lecturas | El dispositivo entra en deep sleep | El ULP obtiene lecturas y se conservan hasta el siguiente envío | Pendiente |

## 8. Retos de la asignatura

Estado provisional basado en la documentación: **Sí** significa que la funcionalidad se describe como implementada; **No*** indica que no consta su implementación (pendiente de confirmación). No equivale a una auditoría del código ni a una prueba independiente.

| Reto | ¿Implementado? | Descripción / evidencia |
| --- | :---: | --- |
| Sensores | Sí | Cuatro módulos; temperatura, humedad, calidad del aire, ruido y luz (CU-02) |
| Actuadores | No* | No figuran actuadores físicos en la BOM |
| Plataforma IoT | Sí | ThingsBoard mediante MQTT (CU-02, CU-03) |
| ↳ Paneles de monitorización de datos | Sí | Paneles por dispositivo e históricos (CU-03) |
| ↳ Alarmas y reglas | Sí | Rule chains, alarmas y notificaciones (CU-04) |
| Punto de acceso para configurar Wi-Fi y/u otros parámetros | Sí | Servidor web, nombre, rol, credenciales Wi-Fi y parámetros de red en NVS (CU-01) |
| Telegram unidireccional | Sí | Envío autónomo de telemetría y alertas (CU-04) |
| Telegram bidireccional | Sí | Comando `/info <deviceName>` y respuesta (CU-05) |
| Bluetooth | No* | No consta utilización; ESP-NOW no es Bluetooth |
| Actualización remota de firmware (OTA) | Sí | Comprobación de versiones desde ThingsBoard; falta evidencia de actualización completa y alcance a nodos (CU-06) |
| Estrategias de ahorro de consumo | Sí | Deep sleep, ULP y envío por lotes (CU-07) |

### 8.1. Punto de acceso y configuración

![Interfaz de configuración del punto de acceso](docs/img/configuracion-ap.jpg)

La configuración permite definir los parámetros del sistema y el rol del dispositivo (nodo o gateway). Los parámetros persisten en NVS. Fuente: memoria p. 8 y presentación diap. 5.

### 8.2. Plataforma IoT: paneles y reglas

![Panel de ThingsBoard](docs/img/thingsboard.jpg)

ThingsBoard muestra las lecturas por nodo y su evolución. Las reglas documentadas procesan telemetrías, generan alarmas, calculan medias por ubicación y gestionan comandos de Telegram.

[Ver captura de la cadena de reglas de telemetría y alarmas](docs/img/reglas-alarmas.png).

### 8.3. Telegram

El bot envía telemetría y notificaciones, y admite consultas de la última lectura mediante `/info <deviceName>`.

[Ver captura de una consulta real al bot](docs/img/telegram.jpg).

### 8.4. OTA y bajo consumo

La presentación (diap. 8) muestra registros de comprobación de versiones OTA, sin una actualización nueva en esa captura. Se debe aportar una prueba de actualización completa y confirmar si afecta también a los nodos sensores.

La diapositiva 9 reporta 15 µA en deep sleep, 85 mA en modo activo, un ciclo de actividad del 2,17 % y una corriente media de 1,86 mA por nodo. Estas cifras son valores declarados en la presentación; no se aporta método de medición, por lo que no deben considerarse medidas verificadas del conjunto con sensores. Pendiente: medir consumo real y duración de batería bajo condiciones especificadas.

## 9. Limitaciones y aspectos de mejora

| Limitación / aspecto pendiente | Impacto | Mejora propuesta |
| --- | --- | --- |
| Prototipo de dos dispositivos | No acredita escalabilidad en un campus completo | Ampliar la red y realizar pruebas de cobertura y carga |
| Búfer de 350 lecturas | Capacidad temporal limitada sin conexión | Validar comportamiento ante desconexiones prolongadas y recuperación |
| Montaje sobre protoboard | Falta evidencia de protección para exteriores | Diseñar una envolvente y validar instalación exterior |
| Consumo y autonomía no verificados con metodología | No se puede dimensionar con seguridad la alimentación autónoma | Medir corriente y autonomía del dispositivo completo |
| Calibración no documentada | Exactitud de las magnitudes no establecida | Contrastar sensores con referencias y documentar calibración |

La primera limitación y la capacidad del búfer proceden de las fuentes; las restantes mejoras son propuestas para completar la validación del prototipo, no fallos constatados por los autores.

## 10. Coste y dedicación reales

### 10.1. Coste en materiales

| Componente | Cantidad | Origen | Coste unitario real (€) | Importe pagado (€) | Reposición estimada (€) |
| --- | ---: | --- | ---: | ---: | ---: |
| ESP32-WROOM-32 | 2 | Inventario SBC | ND | ND | ND |
| Pmod HYGRO | 2 | Inventario SBC | ND | ND | ND |
| Pmod AQS | 2 | Inventario SBC | ND | ND | ND |
| Pmod MIC3 | 2 | Inventario SBC | ND | ND | ND |
| Pmod ALS | 2 | Inventario SBC | ND | ND | ND |
| Protoboard | 2 | Inventario SBC | ND | ND | ND |
| Cables Dupont | ND | Inventario SBC | ND | ND | ND |
| **Total** | | | | **ND** | **ND** |

ND = no disponible. La memoria indica disponibilidad en el inventario, pero no especifica gasto efectivo ni precios. No se ha supuesto un coste de 0 €.

### 10.2. Horas de trabajo reales (horas-persona)

| Actividad | Andrei | Leonardo | Gabriel | Santiago | Total (h) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Selección de hardware | ND | ND | ND | ND | ND |
| Código de sensores | ND | ND | ND | ND | ND |
| Red mesh | ND | ND | ND | ND | ND |
| Integración y OTA | ND | ND | ND | ND | ND |
| ThingsBoard y Telegram | ND | ND | ND | ND | ND |
| Pruebas, documentación y presentación | ND | ND | ND | ND | ND |
| **Total** | **ND** | **ND** | **ND** | **ND** | **ND** |

La memoria contiene una planificación de siete semanas, no un registro de horas reales. Pendiente de completar a partir de la dedicación efectiva del equipo.

## 11. Reproducción del proyecto (recomendado)

- **Entorno:** Espressif-IDE, ESP-IDF y FreeRTOS.
- **Componentes propios documentados:** `wmesh` y `thingsboard` (v0.1.0, según la presentación).
- **Protocolos e interfaces:** Wi-Fi, ESP-NOW, MQTT, HTTP, SNTP, I²C y SPI.
- **Configuración:** NVS y servidor web integrado.
- **Compilación, carga y versiones exactas:** pendientes de revisar el repositorio y el código fuente. No publicar claves de red, contraseñas ni tokens.

---

**Fuentes de este ejemplo:** memoria `ProyectoFinalSBCM02.docx` (pp. 1–8) y presentación `PresentacionSBCM02.pptx` (diap. 3–10). Las fotografías y capturas se han extraído de los documentos originales. Los casos de uso, la tabla de retos y el borrador de arquitectura se han organizado para este README.
