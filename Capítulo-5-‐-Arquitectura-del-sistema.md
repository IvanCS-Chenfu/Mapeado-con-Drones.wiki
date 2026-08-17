# Capítulo 5 ‐ Arquitectura del sistema

[← Capítulo 4: Planificación y desarrollo por fases](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-4-‐-Planificación-y-desarrollo-por-fases) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 6: Entorno de simulación, modelado y control del UAV →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-6-‐-Entorno-de-simulación,-modelado-y-control-del-UAV)

---

## 5.1 Visión general

La arquitectura es centralizada. Cada dron conserva las funciones que requieren respuesta local –captura de cámaras, ORB-SLAM3, estimación visual local, control y planificación inmediata– mientras que el servidor mantiene el conocimiento compartido y realiza las operaciones globales de mayor coste. No existe comunicación directa Dron-Dron: toda coordinación entre agentes se realiza a través del servidor. Esta separación está estrechamente relacionada con el objetivo de bajo coste. La capacidad de cada UAV no se basa en añadir sensores de navegación más completos, sino en aprovechar dos cámaras y descargar al servidor la asociación entre mapas, la optimización, la fusión y, de forma opcional, la reconstrucción densa.

```text
Dron 1
cámaras + ORB-SLAM3                      Servidor central
control/planificación        ⇄
mapa raw y poses globales
anclajes, covisibilidad y loops
Dron 2                           fusión y score de landmarks
cámaras + ORB-SLAM3            ⇄         optimización global
control/planificación                  tareas y reservas multi-dron
reconstrucción densa opcional
Dron n                 ⇄         persistencia/exportación
cámaras + ORB-SLAM3                      GUI y observabilidad
control/planificación
```

*Figura 5.1: Arquitectura lógica centralizada del sistema. Fuente: Elaboración propia.*

## 5.2 Distribución de responsabilidades

### 5.2.1 Dron

Cada UAV debe poder ejecutar las siguientes funciones sin depender de una respuesta del servidor en cada ciclo:

- capturar el par estéreo y publicar la calibración correspondiente;
- ejecutar el tracking local de ORB-SLAM3 y mantener su submapa local;
- publicar orbslam/pose_local y deltas del mapa;

- recibir correcciones globales por KeyFrame y producir una pose local-global utilizable;
- generar/evaluar trayectorias y ejecutar el controlador del cuadricóptero;
- mantener percepción local de profundidad para seguridad;
- ejecutar tareas de alto nivel mediante planificación de horizonte corto;
- enviar propuestas de trayectoria al servidor para coordinación con otros drones;
- transportar los pares estéreo exactos asociados a DenseKF cuando la reconstrucción densa esté habilitada.

### 5.2.2 Servidor

El servidor concentra las funciones compartidas:

- recibir deltas y snapshots de las instancias de ORB-SLAM3;
- mantener datos raw, poses globales, covisibilidad, score y tracks fusionados en autoridades separadas;
- anclar submapas mediante fiduciales y relaciones visuales;
- detectar candidatos de loop, verificarlos geométricamente y decidir fusión u optimización;
- construir y publicar la vista sparse global;
- calcular correcciones para la estimación embarcada de pose;
- generar y asignar tareas de mapeo;
- serializar reservas espaciales entre drones;
- construir y mantener la representación densa global cuando esté activa;
- exportar productos cartográficos y proporcionar datos a la GUI.

## 5.3 Paquetes principales

**Tabla 5.1: Paquetes principales y responsabilidad conceptual.**

| Paquete | Responsabilidad |
|---|---|
| `ORB_SLAM3` | Front-end visual local: tracking, KeyFrames, MapPoints, BoW y covisibilidad local. Es software externo con modificaciones locales justificadas. |
| `orbslam3_ros2` | Wrapper estéreo ROS 2. Publica pose local y deltas del mapa y ofrece snapshots completos. |
| `orbslam3_msgs` | Contrato de mensajes entre wrapper y servidor. |
| `orbslam3_multi` | Backend algorítmico del mapa sparse global: raw, poses, anchors, covisibilidad, loops, fusión, score, optimización y builder. |
| `orbslam3_server` | Adaptador/orquestador ROS 2 del servidor; mantiene workers, colas, backpressure, publicación y coordinación del backend. |
| `dron_individual` | Generación de trayectoria, action server, control y mixer por dron. |
| `lib_tray` | Librería C++ de perfiles temporales de trayectoria. |
| `simulacion_dron` | Gazebo, modelo/sensores, escenarios, launches, RViz2 y herramientas de prueba/observabilidad. |

## 5.4 Separación física prevista del workspace

```text
La Fase 2 reorganiza el código para representar tres despliegues independientes:
1   src /
2   | - - dron /
3   |     | - - dron_individual /
4   |     | - - lib_tray /
5   |     | - - ORB_SLAM3 /
6   |     | - - orbslam3_ros2 /
7   |     ‘-- orbslam3_msgs /
8   | - - servidor /
9   |     | - - orbslam3_multi /
10   |     | - - orbslam3_server /
11   |     ‘-- orbslam3_msgs /
12   ‘-- simulacion /
13         ‘-- simulacion_dron /
```

**Listing 5.1: Distribución física prevista del workspace.**

La copia de orbslam3_msgs en dron y servidor conserva el mismo contrato ROS 2; la copia canónica se mantendrá en servidor y una guarda deberá impedir divergencias. El grupo de simulación integra ambos despliegues, mientras que dron y servidor deben poder compilarse sin encontrarse mutuamente como código fuente.

## 5.5 Interfaces ROS 2 actuales y previstas

Las interfaces que ya forman parte del diseño del wrapper y del backend sparse se resumen en la tabla 5.2. Los contratos de tareas, correcciones y dense se completarán en sus fases propietarias.

**Tabla 5.2: Interfaces principales conocidas del pipeline sparse/control.**

```text
Interfaz                       Dirección           Uso
/dron_X/orbslam/pose_          Dron local      Pose local continua producida por el wrap-
local                                          per.
/dron_X/orbslam/orb_           Dron → servi- Entidades del mapa nuevas o modificadas;
map_delta                      dor             no es una secuencia de “solo KFs nuevos”.
/dron_X/orbslam/get_           Servidor    → Servicio para reconciliar ausencias mediante
full_map                       dron            snapshot completo.
/dron_X/                       Cliente → dron Action server de trayectoria del control de
AccionTrayectoria                              Fase 1.
/global_sparse_cloud           Servidor → con- Nube sparse global publicada por el flujo
sumidores       principal.
/global_keyframes              Servidor → con- Poses/representación global de KeyFrames.
sumidores
/global_mapping/               Servidor → mi- Gate de presión para evitar enviar nuevos
backpressure_active            sión            movimientos cuando el backend requiere
drenaje.
/global_mapping/flow_          Servidor    → Eventos ligeros para visualización del flujo
events                         diagnóstico     runtime.
```

> [!WARNING]
> Pendiente de completar o confirmar: Añadir al anexo de interfaces los mensajes definitivos de corrección de pose (Fase 5), tareas y reservas (Fase 6), GUI (Fase 7) y DenseKF/capturas densas (Fase 8). Incluir campos, QoS, frecuencia y ownership una vez estabilizados.

## 5.6 Identidad de submapas y KeyFrames

La identidad de un mapa local no se reduce al identificador del dron. ORB-SLAM3 puede crear nuevos mapas durante una misma ejecución; por ello la unidad básica es

$$
\text{submapa} = (\texttt{drone\_id},\ \texttt{map\_epoch}).
$$

Un KeyFrame se identifica de forma estable mediante

$$
\text{KF} = (\texttt{drone\_id},\ \texttt{map\_epoch},\ \texttt{local\_kf\_id}).
$$

Esta identidad se reutiliza en fiduciales, correcciones globales y reconstrucción densa. Evita mezclar IDs locales iguales pertenecientes a mapas distintos y permite preservar submapas históricos.

## 5.7 Datos raw y estado derivado

Una decisión central del backend es no sobrescribir la información recibida de ORB-SLAM3. RawMapDatabase conserva poses locales, KeyFrames, MapPoints, descriptores y relaciones raw. Las correcciones viven en estructuras derivadas:

- GlobalPoseStore: poses y anchors en world;
- CovisibilityDatabase: covisibilidad derivada y versionada;
- FusedLandmarkManager: tracks de landmarks equivalentes;
- LandmarkScoreManager: autoridad numérica de score;
- GlobalMapBuilder: vista materializada/publicable.

Separar autoridades facilita comparar antes/después, revalidar decisiones, revertir commits y reconstruir la salida sin destruir la observación original.

## 5.8 Dos flujos de ejecución en el servidor

El backend sparse utiliza dos caminos concurrentes con un único writer por flujo.

```text
Flujo   principal: wrapper → PrimaryQueue → PrimaryWorker                              →
SparseGlobalBackend → raw/poses/score/builder → publicación ROS 2.
Flujo secundario: tareas priorizadas → SecondaryTaskQueue → SecondaryWorker
→ covisibilidad/loop/optimización/fusión → commit breve y dirty sets.
```

*Figura 5.2: Separación conceptual entre flujo principal y trabajo secundario. Fuente: Elaboración propia a partir de la arquitectura del backend.*

Las tareas secundarias se ordenan conceptualmente en tres niveles: MAX para optimización fiducial, MEDIA para actualizaciones derivadas de covisibilidad y BAJA para LoopTask. Existe un único worker secundario y no hay preemption: una tarea activa termina antes de iniciar la siguiente. El flujo principal continúa recibiendo y publicando mientras los cálculos largos trabajan sobre snapshots privados.

## 5.9 ORB-SLAM3 como front-end local

El proyecto no utiliza ORB-SLAM3 como autoridad del mapa global. El front-end conserva tracking, creación de KeyFrames y MapPoints, Local Mapping, BoW y covisibilidad. Se han añadido accesos de solo lectura necesarios para exportar KeyFrames/MapPoints y una guarda numérica en Sim3Solver. Además, el modo loopClosing:0 evita que ORB-SLAM3 aplique por su cuenta loops/merges que modifiquen poses históricas aceptadas por el servidor, manteniendo al mismo tiempo la base de KeyFrames necesaria para relocalización.

> [!WARNING]
> Pendiente de completar o confirmar: En la versión final, incluir una tabla precisa de modificaciones sobre el upstream de ORB-SLAM3, commit base, archivos afectados, motivo y prueba de no regresión. Citar la licencia y documentación del software externo.

## 5.10 Productos de salida

La arquitectura distingue dos productos persistentes:

1. Mapa sparse global: KeyFrames, MapPoints/landmarks fusionados, descriptores y metadatos suficientes para interpretación y futura relocalización.
2. Mapa denso opcional: geometría detallada derivada de estéreo y ligada a la revisión del mapa sparse que la posiciona.

La exportación se diseñará para que ambos puedan guardarse independientemente. Esto permite utilizar únicamente el mapa visual en aplicaciones de localización o generar además geometría densa cuando se necesite una representación física detallada.

---

[← Capítulo 4: Planificación y desarrollo por fases](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-4-‐-Planificación-y-desarrollo-por-fases) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 6: Entorno de simulación, modelado y control del UAV →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-6-‐-Entorno-de-simulación,-modelado-y-control-del-UAV)
