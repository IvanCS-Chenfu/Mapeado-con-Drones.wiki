# Capítulo 6 ‐ Entorno de simulación, modelado y control del UAV

[← Capítulo 5: Arquitectura del sistema](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-5-‐-Arquitectura-del-sistema) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 7: Mapeado sparse global, asociación, fusión y optimización →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-7-‐-Mapeado-sparse-global,-asociación,-fusión-y-optimización)

---

## 6.1 Objetivo de la Fase 1

La primera fase construye la plataforma sobre la que se apoyan el resto de bloques: un UAV físicamente simulado, actuado mediante motores, equipado con cámaras, capaz de recibir objetivos de trayectoria y seguirlos en lazo cerrado. Esta fase también proporciona herramientas de prueba e instrumentación para estudiar la referencia, el estado real y el error de seguimiento.

## 6.2 Pila tecnológica

**Tabla 6.1: Entorno tecnológico de referencia.**

```text
Elemento                     Configuración
Sistema operativo            Ubuntu 22.04.5 LTS (Jammy).
Middleware                   ROS 2 Iron.
Simulador                    Gazebo Classic 11.10.2.
Lenguaje principal           C++.
SLAM                         ORB-SLAM3 estéreo.
Sensores funcionales fina-   Dos cámaras; sin IMU ni GPS.
les
Modelo                       Xacro/URDF parametrizable desarrollado para el proyecto.
Parámetros                   Ficheros YAML con ownership por paquete/grupo.
```

## 6.3 Modelo físico Xacro/URDF

El modelo se genera mediante Xacro a partir de parámetros físicos definidos en YAML. El criterio obligatorio de control corresponde a un cuadricóptero compuesto por cuerpo, cuatro brazos y cuatro motores, con geometría visual, colisiones, joints, masas e inercias. El modelado puede conservar soporte auxiliar para otras configuraciones de brazos, pero la cadena de control validada del TFG se centra en cuatro actuadores. La inserción se automatiza mediante un nodo generador que procesa el Xacro, llama al servicio de spawn de Gazebo y crea cada instancia con nombre y namespace propios. De este modo varios drones comparten una única simulación sin colisionar en nombres de nodos, topics o recursos.

> [!NOTE]
> Figura/diagrama pendiente: Añadir una vista del UAV en Gazebo y un esquema del árbol URDF/Xacro con cuerpo, brazos, motores, frames de cámara y joints. Incluir otra figura con los ejes de referencia y el sentido de giro/torque de cada motor.

## 6.4 Actuación por motor

El plugin plugin_actuar_motores recibe consignas independientes para los cuatro motores y aplica fuerza relativa y torque sobre los links correspondientes. La separación entre comando agregado y actuación individual permite que el controlador trabaje en términos de fuerza total y torque deseado, mientras que un mixer resuelve la distribución entre motores. Los topics de salida del mixer se corresponden con las cuatro posiciones del cuadricóptero: motor/arr_iz, motor/ab_iz, motor/ab_der y motor/arr_der. La implementación construye una matriz de reparto y utiliza pseudoinversa cuando la matriz se aproxima a una situación singular.

> [!WARNING]
> Pendiente de completar o confirmar: Añadir la matriz de mezcla definitiva, convención exacta de signos, distancia de los motores al centro, modelo de torque y saturaciones. Verificar que todas las magnitudes procedan de los YAML físicos y no de constantes duplicadas.

## 6.5 Sensores de simulación y papel de Ground Truth

Durante la Fase 1 se integra un plugin propio de Ground Truth que publica pose, velocidad y aceleración del cuerpo. También se utilizan plugins de cámara de Gazebo para publicar imágenes y camera_info en configuración estéreo. El GT de esta fase no representa un sensor disponible en el dron final. Se utiliza porque permite aislar el problema de control antes de disponer de la estimación local-global de la Fase 5. El objetivo posterior es sustituir completamente sensor/GT/pose y sensor/GT/vel como entradas funcionales de gen_tray y control_calcular_fuerzas. El GT podrá seguir existiendo en simulación únicamente como referencia externa para cuantificar error.

## 6.6 Cámaras y restricción de bajo coste

La plataforma final pretende operar con dos cámaras de prestaciones modestas. En las primeras fases se prioriza una configuración estable para desarrollar el pipeline visual; posteriormente se degradarán de forma controlada las características del sensor para aproximarlas a módulos económicos. Esta prueba es importante porque la filosofía multi-dron pierde interés si cada agente necesita cámaras o sensores de navegación de elevado coste.

No se fijan en esta versión resolución, FPS o FOV de referencia. El modelo concreto se seleccionará mediante especificaciones reales y se trasladará a Gazebo hasta donde el simulador permita reproducirlo.

> [!IMPORTANT]
> Validación y resultados pendientes: Diseñar un experimento de degradación de cámara: configuración nominal frente a una o varias configuraciones económicas. Medir tracking, KeyFrames, MapPoints, loops, error de pose, calidad dense y coste de proceso. Incluir una tabla con especificaciones reales del módulo elegido.

## 6.7 Generación de trayectorias

La librería lib_tray implementa tres generadores independientes del runtime ROS 2:

- GenTrayPol3: polinomio cúbico con condiciones iniciales/finales de posición y velocidad;
- GenTrayVelTrap: perfil de velocidad trapezoidal con fases de aceleración, velocidad constante y deceleración;
- GenTrayElipse: trayectoria elíptica útil para rodear edificios o zonas de interés.

Cada evaluación devuelve para los ejes x, y, z y yaw un vector con posición, velocidad, aceleración, jerk y ratio de progreso. Esta información alimenta tanto al controlador como a las herramientas de representación. El nodo gen_tray envuelve la librería mediante la acción AccionTrayectoria. Un goal nuevo puede sustituir al anterior y la semántica absoluto/relativo se resuelve respecto al estado inicial, incluyendo la rotación de desplazamientos x/y por el yaw del dron.

> [!WARNING]
> Pendiente de completar o confirmar: Incluir las ecuaciones definitivas de los tres generadores, sus condiciones de continuidad y ejemplos de parámetros. Añadir una gráfica representativa de cada perfil para posición, velocidad, aceleración y jerk.

## 6.8 Control en lazo cerrado

La cadena de control de la Fase 1 es

```text
TrayAction → referencia temporal → control de fuerza/torque
→ mixer → motores → Gazebo.
```

El nodo control_calcular_fuerzas compara referencia y estado y aplica un control proporcional-derivativo con ganancias asociadas a posición/velocidad y orientación/velocidad angular. Utiliza masa, inercia, gravedad y geometría del UAV para producir una fuerza total y un torque deseado. aplicar_fuerzas_dron transforma esa consigna en fuerzas individuales. La separación de este controlador respecto al origen del estado es intencionada. Una vez validada la estimación visual de la Fase 5, el controlador debe conservar su arquitectura y cambiar únicamente la fuente de pose/velocidad.

> [!IMPORTANT]
> Validación y resultados pendientes: Documentar la sintonización de ganancias, límites de fuerza/torque y comportamiento ante escalones o trayectorias exigentes. Añadir al menos una prueba punto-a-punto, una trayectoria trapezoidal y una elíptica con error temporal y espacial.

## 6.9 GUI de simulación de la Fase 1

La interfaz gui_tray_multi.py permite seleccionar un dron, construir un goal de trayectoria y enviarlo al action server namespaced correspondiente. Su objetivo es facilitar pruebas del control y confirmar que una orden dirigida a un namespace no mueve los demás UAV. No debe confundirse con la GUI operacional de la Fase 7, que visualizará mapa, tareas y estado global.

## 6.10 Gráficas e instrumentación

La instrumentación de Fase 1 separa adaptadores ROS 2 de un plotter basado en Matplotlib. El feedback de TrayAction permite representar las cinco magnitudes de cada eje y compararlas con GT. La configuración prevista utiliza topics namespaced y un YAML específico para seleccionar modo, ventana temporal, frecuencia y exportación. Las gráficas deben poder mostrar referencia y estado real, así como error de posición o velocidad. El error de yaw debe normalizarse para evitar saltos artificiales alrededor de ±π.

> [!NOTE]
> Figura/diagrama pendiente: Añadir capturas de la GUI de Fase 1 y ejemplos de las gráficas de referencia/real/error. Conservar en el texto solo las figuras que aporten evidencia técnica.

## 6.11 Orientación de las cámaras

El modelo actual se centra en cámaras montadas con orientación fija. Se contempla añadir capacidad para variar el pitch de las cámaras, lo que puede mejorar la selección de vista sin obligar al cuerpo del dron a adoptar una orientación extrema. Esta modificación afecta al URDF/Xacro, a la transformación cámara-cuerpo y, si se utiliza durante navegación activa, a la planificación perceptiva.

> [!WARNING]
> Pendiente de completar o confirmar: Diseñar e implementar, si se confirma, el joint/actuador de pitch de cámara. Documentar rango, velocidad, control, transformación dinámica y cómo se integra con Fases 4–8. No asumir que la planificación utiliza pitch hasta que esta ampliación esté cerrada.

---

[← Capítulo 5: Arquitectura del sistema](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-5-‐-Arquitectura-del-sistema) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 7: Mapeado sparse global, asociación, fusión y optimización →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-7-‐-Mapeado-sparse-global,-asociación,-fusión-y-optimización)
