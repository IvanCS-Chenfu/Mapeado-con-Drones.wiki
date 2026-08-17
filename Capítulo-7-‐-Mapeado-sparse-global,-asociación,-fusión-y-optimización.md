# Capítulo 7 ‐ Mapeado sparse global, asociación, fusión y optimización

[← Capítulo 6: Entorno de simulación, modelado y control del UAV](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-6-‐-Entorno-de-simulación,-modelado-y-control-del-UAV) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 8: Fiduciales visuales y estimación de pose sin Ground Truth →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-8-‐-Fiduciales-visuales-y-estimación-de-pose-sin-Ground-Truth)

---

## 7.1 Papel de ORB-SLAM3 en el sistema

Cada dron ejecuta una instancia local de ORB-SLAM3 en modalidad estéreo. El front-end mantiene tracking, crea KeyFrames y MapPoints, calcula descriptores, BoW y covisibilidad local. El servidor no sustituye estas funciones, sino que utiliza su salida para construir una representación multi-dron. La autoridad global se mantiene fuera de ORB-SLAM3. Para evitar que un cierre interno modifique poses históricas después de haber sido aceptadas por el servidor, el proyecto utiliza el modo loopClosing:0. En esta configuración los KeyFrames se siguen indexando en la base de datos necesaria para relocalización, pero no se acumulan para ejecutar correcciones/merges globales internos. Además, el wrapper necesita accesos de solo lectura a todos los KeyFrames y MapPoints y se ha incorporado una guarda numérica localizada en Sim3Solver.

## 7.2 Wrapper ROS 2 y semántica de los deltas

El wrapper orbslam3_ros2 ejecuta el nodo estéreo y publica orbslam/pose_local y orbslam/orb_map_delta; también ofrece orbslam/get_full_map. El delta contiene entidades nuevas o modificadas, no una secuencia cronológica de “KeyFrames recién creados”. Esta semántica es importante porque ORB-SLAM3 puede modificar datos ya exportados y porque un full snapshot puede devolver de nuevo KFs antiguos para reconciliar ausencias.

> [!NOTE]
> Figura/diagrama pendiente: Añadir un diagrama con cámaras ->ORB-SLAM3 ->wrapper ->OrbMap delta/full snapshot ->servidor. Indicar claramente qué información se conserva local y cuál se transmite.

## 7.3 Migración del servidor y separación de responsabilidades

La Fase 3 parte de una arquitectura anterior más monolítica. La reimplementación conserva una copia legacy como referencia, pero reconstruye el runtime con orbslam3_server como orquestador ROS 2 y orbslam3_multi como backend algorítmico. Esta evolución constituye una decisión de diseño relevante: la lógica de mapa no debe quedar dispersa entre callbacks, publishers y herramientas de visualización.

El backend se organiza alrededor de SparseGlobalBackend y de varias autoridades especializadas:

- RawMapDatabase: estado ORB-SLAM3 raw/local;
- GlobalPoseStore: anchors y poses en world;
- FiducialAnchorManager: primeras observaciones y revisitas fiduciales;
- CovisibilityDatabase: covisibilidad derivada;
- LoopPipeline: BoW, regiones, subnubes, matching, RANSAC y decisión;
- FusedLandmarkManager: tracks transitivos de landmarks;
- LandmarkScoreManager: score de MPs/tracks;
- PoseGraphBuilder, OptimizationManager y OptimizationValidator: optimización privada y validación;
- GlobalMapBuilder: materialización de la vista publicable.

## 7.4 Ingesta principal e inmutabilidad raw

Los mensajes entrantes se procesan mediante un callback ROS ligero que encola trabajo en una FIFO. Un único PrimaryWorker persiste y consume la cola. La operación de RawMapDatabase::InsertDelta() genera un resultado incremental/ChangeSet con las entidades materialmente afectadas. A partir de ese cambio, el mismo flujo principal actualiza lo indispensable para pose, score y publicación. La base raw nunca debe ser corregida por una optimización global. Esta regla permite conservar la estimación original de ORB-SLAM3, recalcular derivados y hacer rollback sin reconstruir artificialmente el pasado. La relación entre pose raw y pose global se resuelve mediante bases separadas y revisiones explícitas.

## 7.5 Primer anclaje fiducial simulado

Durante la Fase 3, antes de disponer de detección visual de tags, el primer anchor se simula utilizando Ground Truth exclusivamente para representar la observación fiducial. FiducialAnchorManager transforma esa observación en una relación entre el submapa local y el marco world. La arquitectura se diseña para que la Fase 4 sustituya únicamente la fuente de la observación, no el mecanismo de autoridad global. El primer anchor inicializa las poses globales de los KFs existentes sin sobrescribir sus poses locales. Las revisitas posteriores se comparan con la pose global esperada y pueden convertirse en restricciones de optimización.

## 7.6 Vista sparse global y publicación incremental

GlobalMapBuilder construye una vista coherente de KeyFrames y landmarks a partir de raw, poses globales, fusiones y score. El builder no es autoridad de ninguno de esos datos; consume revisiones y conjuntos dirty. La publicación de /global_sparse_cloud y /global_keyframes pertenece al flujo principal. Los full snapshots del wrapper se utilizan para reconciliación. El snapshot puede actualizar raw y marcar elementos afectados, pero no debe degradar anchors world ni forzar un escaneo/publicación completa si no existen cambios materiales.

## 7.7 Flujo secundario y prioridades

Las operaciones de covisibilidad, loop, fusión y optimización pueden ser mucho más costosas que insertar un delta. Por ello se ejecutan en una cola secundaria con un único worker persistente. Conceptualmente se distinguen tres prioridades:

MAX optimizaciones fiduciales;

MEDIA actualizaciones derivadas como covisibilidad;

BAJA LoopTask, que incluye desde la búsqueda visual hasta la posible fusión u optimización.

Una tarea activa no se interrumpe. Si llega trabajo más prioritario, espera hasta que termine la tarea en curso y se selecciona a continuación. Esta política evita estados intermedios derivados de preemption y mantiene un máximo de un cálculo secundario activo.

## 7.8 Optimización fiducial: de la revisita al commit

Una revisita con residual suficientemente elevado crea una FiducialOptimizationTask. El procesamiento se divide conceptualmente en varias etapas:

1. revalidar que las revisiones y el target siguen vigentes;
2. construir una ventana privada de KeyFrames del submapa;
3. seleccionar controles y restricciones temporales;
4. resolver una propuesta sobre SE(3) sin modificar bases live;
5. validar la propuesta numérica y geométricamente;
6. construir un patch que incluya KFs de la ventana, KFs llegados durante el solve y continuidad posterior cuando corresponda;
7. comprometer atómicamente en GlobalPoseStore;
8. marcar únicamente los KFs realmente movidos para actualización de la vista pública.

La implementación conserva un registro de continuidad por submapa para que KFs posteriores a un control aceptado hereden de forma coherente la corrección sin sobrescribir su pose raw. Un resultado STALE no debe dejar escrituras parciales.

> [!WARNING]
> Pendiente de completar o confirmar: Al cerrar 3Q, formalizar aquí el problema matemático completo: variables, residuos, matrices/pesos, robustificación, selección de controles, solver, tolerancias y criterios de ACCEPT/REJECT/STALE. No inferir fórmulas que no coincidan con la implementación final.

## 7.9 Covisibilidad derivada

La CovisibilityDatabase mantiene una versión derivada y canónica de la covisibilidad confirmada. Después de un ChangeSet raw, una DatabaseUpdateTask MEDIA prepara un patch fuera de lock y lo compromete de forma breve, versionada e idempotente. La salida de esta etapa activa las LoopTask causales asociadas a KFs elegibles. La covisibilidad tiene dos papeles: limitar/estructurar regiones para asociación y aportar relaciones fuertes al optimizador común. No sustituye a la geometría de loop ni a la observación fiducial absoluta.

## 7.10 Detección de candidatos y regiones BoW

Cada LoopTask utiliza un índice BoW incremental para recuperar posibles coincidencias. La búsqueda se agrupa en regiones candidatas y se aplican filtros de causalidad, identidad y madurez antes de realizar geometría costosa. El diseño limita el número/tamaño de regiones y subnubes para mantener el cálculo acotado. BoW no autoriza una corrección. Su salida es únicamente una hipótesis de similitud visual.

## 7.11 Subnubes, matching y RANSAC

La validación geométrica construye subnubes acotadas alrededor de la query y de cada región candidata. A continuación se realiza matching ORB, reducción de correspondencias y RANSAC 3D–3D. El resultado puede conducir a varias decisiones: candidato de fusión, anchor relativo de un submapa, evidencia para una optimización por loop, rechazo o espera a disponer de más información. Para anclar un submapa todavía no relacionado con world mediante loop se exige evidencia independiente suficiente. El anchor por loop se considera soft: si posteriormente aparece un fiducial directo, el submapa puede reanclarse de forma absoluta y eliminar la dependencia blanda anterior.

> [!IMPORTANT]
> Validación y resultados pendientes: Incluir ejemplos reales de: candidato BoW rechazado por geometría, loop correcto de error bajo, anchor de submapa por loop y caso de error alto que entra en optimización. Mostrar número de correspondencias/inliers y capturas de las regiones cuando sea útil.

## 7.12 Evolución de la fusión de MapPoints

La idea inicial del proyecto consideraba fusionar MapPoints transformados a world cuando fueran próximos espacialmente y sus descriptores fueran similares. Esta regla es útil como intuición, pero resultó insuficiente como arquitectura final: una decisión binaria par-a-par no conserva bien la transitividad, la procedencia ni la evidencia acumulada.

El diseño actual utiliza FusedLandmarkManager. Los matches geométricamente aceptados forman tracks transitivos de observaciones equivalentes. Cada track mantiene identidad estable, miembros/procedencia y un representante o medoid. La fusión se coordina con covisibilidad y score, y el commit se protege con revisiones. Si una dependencia cambió durante el cálculo, la propuesta puede quedar stale y se descarta o revierte sin tocar raw. Esta evolución de diseño se documentará como parte de la aportación de ingeniería: no se oculta el planteamiento inicial, sino que se explica por qué fue sustituido por una estructura capaz de soportar asociaciones multi-dron, rollback y revisiones concurrentes.

## 7.13 Score y evidencia de visibilidad

LandmarkScoreManager es la única autoridad numérica del score. El flujo principal puede actualizar evidencia base asociada a cambios raw, mientras que una fusión incorpora evidencia geométrica positiva y negativa en la misma transacción lógica. La visibilidad sparse se utiliza para no penalizar una observación simplemente porque un punto no aparezca si no existe evidencia de que debería haber sido visible. La vista global no elimina automáticamente todo punto de score bajo. El builder conserva la representación y la GUI de la Fase 7 podrá aplicar un filtro puramente visual. La política exacta de score podrá ajustarse en 3S sin cambiar el ownership.

## 7.14 Optimización covisible común por loop y fiducial

La subfase 3Q unifica las dos fuentes principales de corrección. Las observaciones fiduciales aportan restricciones absolutas; los loops aportan medidas relativas. El grafo común incorpora además continuidad temporal, covisibilidad confirmada, fusiones previas como relaciones blandas medibles y dependencias entre submapas. Los fiduciales hard son los únicos elementos absolutamente inmóviles en world. El optimizador construye el subgrafo mínimo conectado necesario para resolver la inconsistencia, reutiliza el builder, solver, validator y commit ya creados para las revisitas fiduciales y mantiene los inliers de la LoopTask para una posible fusión posterior. Una fusión que finalmente no supere sus guardas no invalida por sí sola una corrección de pose geométricamente válida. Cuando una LoopTask entra en optimización se activa un gate de misión para no iniciar un nuevo movimiento durante la corrección. El goal que ya está activo no se cancela, y el flujo principal continúa recibiendo información.

> [!IMPORTANT]
> Validación y resultados pendientes: Completar 3Q con el grafo definitivo, matriz de pruebas, casos intra/inter-dron, loops con dos apoyos independientes, revisitas fiduciales, métricas de convergencia, commits, stale/retry, impacto sobre fusiones y comparación de mapas antes/después.

## 7.15 Atomicidad, rollback y datos tardíos

Los cálculos secundarios trabajan sobre snapshots. Antes del commit se comparan revisiones de las entidades utilizadas. Si alguna dependencia cambió, el intento termina como stale y no debe hacer visible un estado parcial. En los commits multi-base, si falla una etapa posterior se revierte lo ya aplicado. Los KeyFrames que llegan durante una optimización no se ignoran. La continuidad del submapa y el commit pueden incorporar KFs de la ventana que se materializaron tarde y propagar la corrección a una cola posterior compatible. Esta responsabilidad se diseñó inicialmente como una subfase separada (3R) y terminó absorbida por los mecanismos de continuidad/commit, ejemplo explícito de evolución del diseño durante el desarrollo.

## 7.16 Observabilidad y backpressure

RViz2 muestra nube sparse y KeyFrames. En paralelo, un visualizador JavaScript representa eventos reales entre componentes del pipeline. Ambos son diagnósticos best-effort y pueden descartar telemetría sin cambiar resultados. El backpressure evita crecimiento ilimitado de colas o lanzar nuevos movimientos cuando el backend no puede drenar con suficiente rapidez. La política combina high/low watermarks, optimización activa y guardas de progreso. La prioridad es proteger la ingesta raw y la consistencia: nunca se debe ganar velocidad saltando validaciones, omitiendo commits raw o publicando un mapa parcial.

> [!IMPORTANT]
> Validación y resultados pendientes: Añadir al cierre de la Fase 3 percentiles de tiempo por etapa, profundidades máximas de colas, memoria/CPU, número de tareas procesadas, stale/coalescing, publicaciones y comparación con observabilidad activada/desactivada.

## 7.17 Salida sparse y reutilización

La salida final de esta fase no debe ser una unión bruta de todos los MapPoints locales. La nube publicada utiliza posiciones globales coherentes y la información de tracks/score. Además de la vista de RViz2, el proyecto pretende disponer de un formato persistente que conserve la estructura sparse y los descriptores necesarios para reutilización posterior.

> [!WARNING]
> Pendiente de completar o confirmar: Definir en Fase 9 el formato de exportación/carga del mapa sparse, versión, unidades, frames, KeyFrames, landmarks, descriptores, vocabulario/referencias necesarias y prueba de relocalización de un agente que no participó en la adquisición original.

---

[← Capítulo 6: Entorno de simulación, modelado y control del UAV](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-6-‐-Entorno-de-simulación,-modelado-y-control-del-UAV) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 8: Fiduciales visuales y estimación de pose sin Ground Truth →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-8-‐-Fiduciales-visuales-y-estimación-de-pose-sin-Ground-Truth)
