# Capítulo 9 ‐ Asignación de tareas y planificación cooperativa

[← Capítulo 8: Fiduciales visuales y estimación de pose sin Ground Truth](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-8-‐-Fiduciales-visuales-y-estimación-de-pose-sin-Ground-Truth) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 10: Interfaz 3D de supervisión y operación →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-10-‐-Interfaz-3D-de-supervisión-y-operación)

---

## 9.1 Objetivo de la Fase 6

La Fase 6 transforma un objetivo de mapeo en una misión autónoma multi-dron. El servidor conoce el trabajo pendiente y arbitra conflictos entre agentes; cada dron decide cómo ejecutar localmente una tarea teniendo en cuenta geometría, profundidad y calidad de tracking. El diseño evita imponer una ruta rígida sobre un entorno desconocido. Una tarea describe cobertura; una trayectoria es una solución local y temporal para progresar dentro de esa tarea.

## 9.2 Configuración de misión

La misión se define mediante tarea_principal.yaml. El parámetro mapping_roi representa la región que interesa reconstruir, mientras que flight_bounds establece un límite duro independiente que impide alejarse en exceso. Ambos se expresan como cuboides axis-aligned en world. El ROI se divide verticalmente mediante level_height. Se generan puntos nominales por nivel que actúan como semillas de cobertura. No se exige que todos los drones terminen un nivel antes de comenzar otro; si existen agentes disponibles pueden repartirse entre diferentes alturas.

> [!NOTE]
> Figura/diagrama pendiente: Añadir un esquema del ROI, flight_bounds, niveles verticales y puntos nominales A-B-C-D alrededor del escenario de referencia.

## 9.3 Tareas MAP_SECTION

Una MAP_SECTION no representa una curva obligatoria, sino una región/sección que debe quedar observada. El baseline utiliza secuencias nominales A–B–C con solape deliberado entre tareas vecinas, de forma que B–C puede pertenecer a dos secciones consecutivas. El sentido puede elegirse por cercanía/coste a las entradas disponibles. El objetivo es que el mismo concepto funcione en una fachada, una geometría en L, pasillos o zonas interiores. Las regiones físicamente inaccesibles deben clasificarse y no bloquear indefinidamente el cierre de la misión.

## 9.4 Ciclo de vida de tareas

El servidor mantiene la autoridad de estado de misión y una cola global. Los contratos ROS 2 separan asignación, petición de nueva tarea, progreso, finalización y error. El dron dispone de un ejecutor de alto nivel que mantiene el lifecycle local y coordina planner, reservas y TrayAction. La identidad de una tarea y la de una trayectoria son distintas: una tarea larga puede requerir muchas trayectorias cortas, cancelaciones y replanning.

## 9.5 Trayectorias multi-waypoint

Las trayectorias locales utilizan waypoints (x, y, z, yaw). lib_tray y TrayAction se ampliarán para evaluar múltiples segmentos sin eliminar los modos legacy de Fase 1. Cada trayectoria tiene límites configurables de distancia/duración para conservar un horizonte corto y facilitar la reacción ante nueva geometría.

> [!WARNING]
> Pendiente de completar o confirmar: Documentar el mensaje definitivo de trayectoria, interpolación entre waypoints, continuidad de yaw, límites de velocidad/aceleración y semántica de cancelación.

## 9.6 Percepción local de obstáculos

La autoridad de seguridad frente a obstáculos es la profundidad estéreo local. Los MapPoints sparse pueden aportar información de tracking o sugerir geometría, pero no bastan para autorizar que un volumen sea atravesable. Esta separación evita confundir una representación visual incompleta con un mapa de ocupación de seguridad. La Fase 6 utiliza una percepción temporal; la occupancy densa global de la Fase 8 podrá mejorar la planificación posterior, pero el dron debe seguir comprobando profundidad local para objetos o paredes aún no integrados.

## 9.7 Estado de tracking y planificación perceptiva

El planificador debe recibir información ligera sobre el estado de tracking y el soporte visual actual de ORB-SLAM3. El yaw se selecciona no solo por geometría de movimiento, sino para conservar vistas con suficiente información. Giros de inspección deben abortarse o modificarse si el soporte visual cae de forma peligrosa. Si finalmente se incorpora control de pitch de cámara, esta capa será el punto natural para decidir si la orientación del sensor puede optimizarse independientemente del cuerpo. Esa extensión no se considera parte del contrato actual hasta que la Fase 1 la cierre.

## 9.8 Cobertura adaptativa y frontiers

La cobertura se construye descubriendo progresivamente el espacio accesible de la sección. Los frontiers y la geometría local permiten decidir hacia dónde continuar cuando el entorno real difiere de los puntos nominales. Se utiliza un enfoque receding-horizon: antes de comprometer una ruta larga, el dron ejecuta segmentos breves y reevalúa el entorno. Cuando aparece una pared, un obstáculo o una pérdida de calidad visual, el segmento actual puede cancelarse, se libera su reserva y se calcula una alternativa sin cancelar necesariamente la tarea completa.

## 9.9 Reservas espaciales Dron-Dron

El servidor mantiene una cola serializada de propuestas de trayectoria y una única versión aceptada como reserva activa por dron. La coordinación se basa en corredores tridimensionales que incluyen el volumen físico del UAV y un margen de seguridad/error. Un dron estacionario también ocupa volumen. La política baseline es deliberadamente conservadora y puramente espacial: si dos corredores se intersectan, la segunda propuesta se rechaza aunque sus tiempos previstos no coincidan. Esta decisión evita depender de sincronización temporal precisa entre agentes o red.

## 9.10 Sugerencias de desvío

Ante un conflicto Dron-Dron el servidor puede proponer uno o varios puntos intermedios, por ejemplo una alternativa A–C–B. Este punto C es únicamente un hint respecto a otros drones. El servidor no conoce necesariamente paredes locales con la misma frescura que el UAV; por tanto, el dron debe validar el desvío con su percepción y volver a presentar la trayectoria completa para reserva.

## 9.11 Comportamientos especiales

Se contemplan dos tareas especiales:

ANCHOR_SUBMAP búsqueda local y conservadora de fiducial/loop cuando se ha perdido la referencia global pero se conserva tracking local;

GO_TO orden absoluta (x, y, z, yaw) de prioridad alta pendiente, reutilizada por la GUI de la Fase 7 y sometida al mismo planner y sistema de reservas.

Una orden GO_TO no debe saltarse seguridad ni enviar directamente una consigna al controlador de baja frecuencia.

> [!IMPORTANT]
> Validación y resultados pendientes: Añadir escenarios de cobertura exterior, geometría en L/pasillo y conflicto multi-dron. Documentar trayectorias propuestas/rechazadas, replanning, frontiers, pérdida de tracking y tiempo de finalización. Incluir una visualización 3D de los corredores reservados.

---

[← Capítulo 8: Fiduciales visuales y estimación de pose sin Ground Truth](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-8-‐-Fiduciales-visuales-y-estimación-de-pose-sin-Ground-Truth) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 10: Interfaz 3D de supervisión y operación →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-10-‐-Interfaz-3D-de-supervisión-y-operación)
