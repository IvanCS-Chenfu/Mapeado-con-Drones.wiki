# Capítulo 1 ‐ Introducción

[← Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 2: Antecedentes y estado del arte →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-2-‐-Antecedentes-y-estado-del-arte)

---

## 1.1 Contexto y motivación

La reconstrucción tridimensional de edificios y zonas extensas mediante vehículos aéreos no tripulados puede ser útil en cartografía, inspección, documentación, mantenimiento, planificación y análisis de entornos. Cuando la adquisición se realiza con un único UAV, todo el espacio debe recorrerse secuencialmente. Esto puede aumentar el tiempo de exploración, reducir la redundancia de observaciones y dificultar la cobertura de zonas ocultas. Este TFG plantea una alternativa cooperativa basada en varios drones que observan simultáneamente regiones diferentes. La motivación no consiste únicamente en aumentar el número de cámaras, sino en estudiar una arquitectura que pueda escalar hacia un número elevado de agentes. Para ello se adopta como principio de diseño que cada dron sea lo más sencillo y económico posible: la percepción funcional se limita a un par de cámaras y se evita depender de GPS, IMU u otros sensores de navegación de mayor coste. El procesamiento global, la asociación de mapas y la coordinación se concentran en un servidor central. La restricción de bajo coste no se formula como una minimización económica exacta, ya que el TFG no parte de un presupuesto cerrado ni de una plataforma física definitiva. Se utiliza como una restricción arquitectónica: si el objetivo es que numerosos drones trabajen de forma paralela, la inteligencia embarcada y el conjunto de sensores no deben crecer innecesariamente con cada unidad. En la validación se pretende aproximar en Gazebo las prestaciones de cámaras económicas, tomando como referencia futura módulos de la familia ESP32-CAM o equivalentes, sin fijar todavía un modelo concreto.

> [!WARNING]
> Pendiente de completar o confirmar: Cuando se seleccione la cámara económica de referencia, documentar fabricante/modelo y reproducir en Gazebo, en la medida posible, resolución, FPS, FOV, distorsión, ruido, compresión y cualquier otra limitación relevante. Justificar qué parámetros pueden simularse con fidelidad y cuáles no.

## 1.2 Problema abordado

El problema central es construir una representación global coherente a partir de estimaciones visuales locales producidas por múltiples instancias de ORB-SLAM3. Cada dron crea su propio mapa local y puede sufrir deriva, reinicios o creación de nuevos mapas. El servidor debe mantener la identidad de estas representaciones, relacionarlas mediante información absoluta y relativa, fusionar observaciones redundantes y corregir las poses sin alterar los datos raw recibidos del front-end.

La arquitectura debe resolver además un segundo problema: los agentes deben moverse de forma autónoma por un entorno inicialmente desconocido. El servidor asigna trabajo de alto nivel y coordina los posibles conflictos entre drones, mientras que cada UAV conserva la responsabilidad de planificar y comprobar localmente la seguridad de su movimiento. Esta separación permite mantener la respuesta de control cerca del vehículo y evitar que la latencia de red entre en el lazo de alta frecuencia. Finalmente, el sistema persigue dos productos cartográficos diferentes. El primero es un mapa sparse reutilizable, formado por KeyFrames, MapPoints, descriptores y relaciones visuales que pueden servir posteriormente para relocalización y navegación. El segundo es una reconstrucción densa opcional, orientada a obtener geometría detallada del entorno para visualización, análisis y posibles procesos posteriores de mallado o fabricación.

## 1.3 Hipótesis de diseño

El trabajo se apoya en las siguientes ideas de partida:

- varios agentes sencillos pueden reducir el tiempo de adquisición al observar simultáneamente regiones distintas;
- el mapa visual sparse es una salida útil por sí misma y no debe considerarse únicamente un paso intermedio hacia la nube densa;
- un servidor central puede concentrar la optimización, la fusión y la coordinación global sin convertir el dron en un cliente dependiente de la red para cada frame;
- una arquitectura con datos raw inmutables y estado derivado versionado facilita la validación, el rollback y la reproducibilidad;
- la reconstrucción densa debe poder activarse o desactivarse sin invalidar el pipeline sparse, de forma que el sistema pueda emplearse también en aplicaciones donde solo interesa un mapa visual para localización.

## 1.4 Objetivos

### 1.4.1 Objetivo general

Desarrollar e implementar un sistema cooperativo de SLAM multidrón capaz de construir y exportar una representación visual global de un entorno utilizando UAV de bajo coste, coordinando el movimiento de los agentes y manteniendo la posibilidad de generar una reconstrucción tridimensional densa cuando la aplicación lo requiera.

### 1.4.2 Objetivos específicos

1. Diseñar y validar en Gazebo un cuadricóptero simulado con actuación, cámaras, generación de trayectorias y control en lazo cerrado.
2. Mantener como principio funcional que cada dron utilice únicamente dos cámaras para percepción y navegación, sin GPS ni IMU.

3. Integrar ORB-SLAM3 estéreo como front-end visual local y exponer mediante ROS 2 la pose local y los elementos necesarios del mapa.
4. Diseñar una arquitectura centralizada que mantenga separados los datos raw de ORB-SLAM3 y el estado global corregido.
5. Construir un mapa sparse global multi-dron preservando la identidad (drone_id,map_epoch) de cada submapa.
6. Anclar submapas mediante fiduciales visuales y relacionar zonas comunes mediante BoW, covisibilidad, matching y validación geométrica con RANSAC.
7. Fusionar observaciones redundantes mediante tracks de landmarks, evidencia geométrica y un sistema de score centralizado.
8. Desarrollar un optimizador común sobre SE(3) para restricciones fiduciales absolutas y relaciones visuales relativas, con validación, commit atómico y rollback.
9. Eliminar del camino funcional final la dependencia de Ground Truth para pose y velocidad, combinando la pose local de ORB-SLAM3 con correcciones globales del servidor.
10. Generar misiones de mapeo, asignar tareas y ejecutar planificación local con percepción estéreo, replanning y coordinación Dron-Dron mediante reservas espaciales.
11. Implementar una GUI 3D propia para supervisar mapa, drones, KeyFrames, fiduciales, trayectorias y tareas.
12. Construir de forma opcional una nube densa global en el servidor a partir de los pares estéreo asociados a KeyFrames, manteniendo la capacidad de reintegración tras optimizaciones.
13. Exportar los productos cartográficos con metadatos suficientes para su reutilización y reproducibilidad; en particular, el mapa sparse debe conservar la información necesaria para futuras tareas de relocalización.
14. Evaluar coherencia, precisión, cobertura, calidad densa, escalabilidad, consumo de recursos y comportamiento con cámaras de prestaciones reducidas.
15. Documentar el sistema, las decisiones de diseño, configuraciones, pruebas y limitaciones de forma reproducible.

## 1.5 Alcance y límites

El TFG se valida principalmente en simulación con Ubuntu 22.04.5, ROS 2 Iron y Gazebo Classic 11.10.2. El sistema utiliza C++ como lenguaje principal y un modelo de UAV desarrollado dentro del proyecto. No se integra PX4, MAVROS ni MAVSDK, y no se modelan de forma detallada pérdidas de red, interferencias o protocolos inalámbricos. El simulador puede publicar Ground Truth para facilitar la construcción inicial del control, representar temporalmente fiduciales simulados, depurar y calcular métricas externas. Sin embargo, el objetivo funcional es que el mapa sparse, la nube densa, la pose utilizada por navegación y las decisiones de asociación no dependan de GT. Esta distinción se mantiene durante toda la memoria.

La visión de largo plazo del proyecto es compatible con un gran número de robots o UAV cooperativos capaces de cartografiar zonas extensas. Un escenario conceptual sería desplegar numerosos agentes de bajo coste sobre una zona urbana y repartir entre ellos el trabajo de adquisición. Esta visión no se considera una demostración del TFG: un despliegue real de ese tipo requeriría resolver normativa aérea, seguridad, comunicaciones, autonomía energética, interacción con personas, robustez ambiental y otros problemas fuera del alcance actual.

## 1.6 Aportación propia y software de terceros

ORB-SLAM3 se utiliza como front-end visual de terceros y se conserva conceptualmente separado del backend multi-dron. El trabajo propio incluye el modelado y control del UAV, el wrapper e integración ROS 2, la arquitectura de servidor, las bases de datos derivadas, el pipeline de asociación y fusión, la optimización global, la coordinación de tareas y trayectorias, las herramientas de observabilidad, la futura GUI operacional y el backend de reconstrucción densa. La memoria distinguirá en todo momento entre código reutilizado, modificaciones locales justificadas y componentes diseñados específicamente para el TFG. En particular, se ha configurado ORB-SLAM3 para conservar tracking, Local Mapping, KeyFrames, MapPoints, BoW y covisibilidad local sin concederle autoridad para aplicar cierres de bucle globales que pudieran modificar silenciosamente el mapa ya aceptado por el servidor.

## 1.7 Organización de la memoria

Tras esta introducción se revisan los antecedentes y el estado del arte. A continuación se definen requisitos y metodología y se presenta la planificación completa por fases y subfases. Los capítulos técnicos describen la arquitectura, el entorno de simulación y control, el mapa sparse global, los fiduciales y la localización sin GT, la planificación cooperativa, la GUI y la reconstrucción densa. Los capítulos finales recogen el diseño experimental, los resultados, aplicaciones derivadas, conclusiones y líneas futuras.

---

[← Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 2: Antecedentes y estado del arte →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-2-‐-Antecedentes-y-estado-del-arte)
