# Capítulo 4 ‐ Planificación y desarrollo por fases

[← Capítulo 3: Requisitos y metodología](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-3-‐-Requisitos-y-metodología) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 5: Arquitectura del sistema →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-5-‐-Arquitectura-del-sistema)

---

## 4.1 Criterio de descomposición

El desarrollo se ha organizado en nueve fases y, dentro de las ocho primeras, en subfases con responsabilidad concreta. Esta división permite introducir complejidad de forma controlada, conservar trazabilidad y evitar que una prueba de integración o una mejora de rendimiento oculte un fallo de arquitectura. La numeración describe el pipeline de ingeniería, no la estructura de capítulos de la memoria. La secuencia presenta una particularidad: la Fase 3 comenzó antes de definir la reorganización física de la Fase 2. Por este motivo, la separación de paquetes se ejecuta después de cerrar el mapa sparse global. El orden previsto de ejecución es, por tanto, Fase 1, Fase 3, Fase 2 y posteriormente Fases 4–9 según sus dependencias.

**Tabla 4.1: Fases principales del proyecto.**

```text
Fase       Nombre                         Resultado perseguido
1          Control del dron en simula- UAV simulado actuado y controlado, con cámaras,
           ción                        trayectorias, GUI de prueba e instrumentación.
2          Separación de paquetes      Workspace dividido en software de dron, servidor
                                       y simulación, con builds y configuración desacopla-
                                       dos.
3          Mapa sparse global multi- Mapa global coherente con asociación, fusión, score
           dron                        y optimización segura.
4          Fiducial visual             Anclaje y revisitas mediante detección visual de
                                       tags sin GT funcional.
5          Pose/velocidad sin GT       Navegación y control alimentados por estimación
                                       visual local-global.
6          Tareas y trayectorias       Cobertura autónoma del ROI, planificación percep-
                                       tiva y coordinación Dron-Dron.
7          GUI 3D                      Supervisión y operación multi-dron mediante inter-
                                       faz propia.
8          Nube densa global           Reconstrucción densa opcional, reintegrable, fusio-
                                       nada y exportable.
9          Integración y mejoras       Hardening global, exportaciones, postprocesado y
                                       mejoras decididas tras evaluar el sistema completo.
```

## 4.2 Fase 1: Control del dron en simulación

Construye la plataforma de simulación y la cadena de control del UAV. Incluye modelo físico, sensores, actuación, generadores de trayectoria, control en lazo cerrado, GUI de prueba e instrumentación gráfica.

```text
  ID        Subfase                           Finalidad
  1A        Entorno base de Gazebo            Crear un launch de simulacion_dron que arranque una
                                              única instancia de Gazebo Classic con el mundo selec-
                                              cionado en YAML, cargue libgazebo_ros_factory.so y
                                              deje disponibles el reloj de simulación y /spawn_entity
                                              para las subfases posteriores. Esta subfase no inserta
                                              drones, no arranca control, no abre la GUI y no inicia
                                              ORB-SLAM3 ni el servidor global.
  1B        Modelo físico Xacro/URDF del      Definir un modelo físico parametrizable del dron me-
            dron                              diante Xacro que genere un URDF válido a partir de
                                              hardware.yaml. El cierre obligatorio corresponde a un
                                              cuadricóptero de cuatro motores formado por cuerpo,
                                              cuatro brazos y cuatro motores, con geometría visual,
                                              colisiones, joints, masas e inercias. Se puede conservar
                                              soporte de modelado para seis u ocho brazos, pero no
                                              forma parte del criterio obligatorio de control.
  1C        Nodo generador e inserción de     Crear el nodo generador_URDF que lee configuración
            uno o varios drones               física y de simulación, procesa dron_plugins.xacro, lla-
                                              ma a /spawn_entity y crea una instancia con nombre
                                              y namespace propios. Integrarlo en un launch multi-
                                              dron capaz de generar uno o más drones dentro de
                                              una única instancia de Gazebo.
  1D        Plugin de fuerzas y torques por   Crear plugin_actuar_motores, integrarlo en el Xacro
            motor                             y comprobar desde terminal que publicar consignas
                                              de fuerza en los cuatro topics de motor genera fuerza
                                              relativa y torque sobre los links correctos, produciendo
                                              movimiento observable del cuadricóptero en Gazebo.
                                              La actuación manual puede contemplar 6 u 8 links,
                                              pero el requisito de fase y las pruebas obligatorias son
                                              para 4 motores.
  1E        Sensores simulados: Ground        Integrar en el Xacro: 1. el plugin propio plu-
            Truth y cámaras                   gin_sensor_groundtrurh, que publica pose, velocidad
                                              y aceleración del link cuerpo; 2. el plugin estándar
                                              libgazebo_ros_camera.so, que publica imágenes y ca-
                                              mera_info para configuración mono o estéreo. Com-
                                              probar los topics de GT y visualizar las imágenes en
                                              RViz2. El GT se acepta en la Fase 1 como estado
                                              para el control, pero deberá eliminarse como entrada
                                              funcional en la Fase 5.
```

```text
ID        Subfase                            Finalidad
1F        Librería    de     trayectorias    Crear una librería C++ independiente de ROS 2 run-
lib_tray y tests                   time que genere y evalúe referencias temporales pa-
ra cuatro ejes conceptuales (x, y, z, yaw) mediante:
GenTrayPol3 GenTrayVelTrap GenTrayElipse Cada
evaluación devuelve por eje: [posición, velocidad, acele-
ración, jerk, ratio] La librería debe tener tests automá-
ticos deterministas, no solo ejecutables que imprimen
valores.
1G        Generación y control de trayec-    Crear el control completo en lazo cerrado para un cua-
toria del dron                     dricóptero de cuatro motores: TrayAction / gen_tray
→ feedback temporal → control_calcular_fuerzas →
control/tray/fuerza + control/tray/torque → apli-
car_fuerzas_dron → cuatro topics motor/* → plu-
gin_actuar_motores → Gazebo El estado actual se
toma de GT. Esta dependencia es aceptada en Fase 1
y deberá sustituirse en Fase 5.
1H        GUI de simulación multi-dron       Crear una GUI de simulación que lea el número y na-
y cierre integral                  mespace base de sim_dron.yaml, permita seleccionar
un dron, construir un goal TrayAction y enviarlo al
action server namespaced. Probar en Gazebo que se
mueve exclusivamente el dron seleccionado. Esta GUI
es una herramienta de prueba de la Fase 1. No es la
GUI operacional de mapa, tareas y misiones prevista
para la Fase 7.
1I        Gráficas de trayectorias, estado   Crear gráficas de referencia, estado real y error de
y error de seguimiento             seguimiento para interpretar los generadores de tra-
yectoria y validar el comportamiento del cuadricóptero
durante y después de cada maniobra.
```

> [!WARNING]
> Pendiente de completar o confirmar: Completar el cierre documental de la Fase 1 con capturas del modelo, parámetros finales, pruebas de las trayectorias y gráficas de seguimiento. Añadir también la ampliación prevista para orientar las cámaras en pitch si finalmente se incorpora al modelo.

## 4.3 Fase 2: Separación de paquetes y despliegues

Reorganiza físicamente el workspace para aproximarlo a un despliegue real. Aunque su número sea 2, su ejecución se pospone hasta cerrar la Fase 3 para no mover paquetes durante la estabilización del backend sparse.

```text
  ID        Subfase                            Finalidad
  2A        Crear los tres grupos y trasla-    Crear dentro de src/ los grupos dron, servidor y simu-
            dar los paquetes                   lacion, trasladar cada paquete a su grupo acordado
                                               y duplicar de forma controlada el paquete completo
                                               orbslam3_msgs entre Dron y Servidor. La subfase de-
                                               be cambiar la ubicación física sin cambiar la identidad
                                               ROS 2, la semántica de las interfaces ni el comporta-
                                               miento funcional de los nodos.
  2B        Limpiar artefactos y compilar      Eliminar artefactos heredados y demostrar compila-
            paquete a paquete por grupos       ciones limpias por paquete y por grupo, verificando
                                               que dron, servidor y simulación respetan las depen-
                                               dencias previstas y no se benefician de residuos de
                                               builds anteriores.
  2C        Reorganizar YAML, paráme-          Reorganizar YAML, parámetros, launches y recursos
            tros, launch y recursos de con-    para que cada dato tenga un propietario lógico, se evi-
            figuración                         ten duplicados dentro de un grupo y cualquier réplica
                                               necesaria entre grupos sea explícita y verificable.
  2D        Comprobar el funcionamiento        Ejecutar una regresión funcional completa tras la se-
            completo tras la separación        paración, comprobando descubrimiento de paquetes,
                                               configuración, interfaces ROS 2, namespaces, recursos
                                               instalados y comportamiento conjunto.
  2E        Actualizar toda la documenta-      Actualizar el contexto y la documentación técnica
            ción y el contexto de Codex        para que la nueva estructura física sea la única distri-
                                               bución vigente, incluyendo la razón de las dos copias
                                               de orbslam3_msgs y cuál actúa como canónica.
  2F        Crear el diagrama arquitectóni-    Crear un visualizador arquitectónico que muestre gru-
            co estático y en vivo              pos, paquetes, interfaces y flujos principales, comple-
                                               mentando la estructura estática con información de
                                               ejecución cuando resulte útil.
  2G        Guardas automáticas, regresión     Añadir guardas automáticas frente a regresiones de
            final y cierre de Fase 2           estructura, interfaces, YAML y documentación, repetir
                                               los builds/pruebas de cierre y retirar compatibilidad
                                               antigua solo cuando su sustitución esté demostrada.
```

## 4.4 Fase 3: Mapa sparse global multi-dron

Construye el mapa sparse global multi-dron y constituye el núcleo algorítmico del TFG. La fase migra desde un servidor monolítico a un backend con datos raw, poses globales, covisibilidad, loops, fusión, score y optimización segura.

```text
  ID        Subfase                            Finalidad
  3A        Baseline del servidor actual an-   Capturar una baseline reproducible del servidor pre-
            tes de la migración                vio a la migración, con simulación y logs suficientes
                                               para comparar el comportamiento antes y después de
                                               separar el adaptador ROS 2 del backend algorítmico.
```

```text
ID        Subfase                           Finalidad
3B        Servidor mínimo, congelación y   Crear el servidor mínimo limpio y congelar la imple-
grafo runtime base               mentación anterior como referencia, estableciendo el
grafo runtime básico sin introducir todavía anclaje,
loops, fusión, optimización ni publicación global com-
pleta.
3C        Ingesta raw, flujo principal y Reconstruir la ruta principal de ingesta desde los
backpressure basico              wrappers hasta RawMapDatabase mediante una Pri-
maryQueue FIFO y un PrimaryWorker persistente,
incorporando la base del mecanismo de backpressure.
3D        backend incremental y Global- Introducir GlobalPoseStore como autoridad ligera del
PoseStore ligero                 estado global derivado, separándolo de RawMapData-
base, que conserva poses locales y demás información
original de ORB-SLAM3.
3E        FiducialAnchorManager y pri- Implementar el primer anclaje absoluto de un submapa
mer anclaje simulado             mediante un fiducial simulado con GT de Gazebo,
dejando la arquitectura preparada para sustituir esa
fuente por detección visual real en la Fase 4.
3F        GlobalMapBuilder incremental, Crear la primera vista sparse global coherente median-
score base y publicacion sparse te LandmarkScoreManager y GlobalMapBuilder, con
publicación incremental de KeyFrames y nube global
sin convertir el builder en autoridad de score o poses.
3G        Full snapshot y reconciliacion Añadir snapshots completos para reconciliar deltas
incremental diferida             perdidos o modificaciones antiguas de ORB-SLAM3
de forma incremental, respetando las autoridades de
raw, poses, score y builder.
3H        Revisita fiducial y planificador Gestionar revisitas fiduciales y crear la infraestructura
secundario                       secundaria mínima: las observaciones absolutas gene-
ran tareas MAX para un único SecondaryWorker, sin
bloquear la ingesta principal.
3I        Grafo temporal mono-submapa Construir un problema privado y determinista de po-
se graph para una ventana temporal acotada de un
mismo submapa, fijando controles y relaciones tem-
porales antes de ampliar el grafo con otras fuentes de
conectividad.
3J        Optimizacion privada del grafo Resolver el PoseGraphProblem inmutable de 3I y de-
fiducial                         volver una OptimizationProposal privada. 3J no modi-
fica ninguna base de datos, no publica y no decide por
si sola el commit. PoseGraphBuilder → Optimization-
Manager → OptimizationProposal La optimizacion
debe llevar el KF fiducial target a su observacion abso-
luta sin mover el control hard anterior y conservando
de forma razonable la geometria relativa temporal de
la ventana.
3K        Commit atomico y propagacion Transformar una OptimizationProposal válida en un
de poses                         patch coherente para GlobalPoseStore, propagando
poses a la ventana y a KeyFrames relacionados y
aplicándolo mediante un commit único.
```

```text
  ID        Subfase                           Finalidad
  3L        Validacion, refinamiento y cie-   Validar numérica y geométricamente la propuesta com-
            rre fiducial                      pleta antes del commit, permitir refinamiento cuando
                                              corresponda y garantizar que un fallo no deja visible
                                              un estado parcial o incoherente.
  3M        CovisibilityDatabase y Databa-    Crear CovisibilityDatabase como base derivada y acti-
            seUpdateTask MEDIA                var DatabaseUpdateTask con prioridad MEDIA para
                                              actualizar covisibilidad fuera de locks largos y lanzar
                                              posteriormente búsquedas de loop elegibles.
  3N        LoopTask, indice BoW y regio-     Crear una LoopTask BAJA por KeyFrame elegible,
            nes candidatas                    mantener un índice BoW incremental, filtrar candi-
                                              datos y agruparlos en regiones antes de la validación
                                              geométrica.
  3O        Geometria de loop y anclaje por   Validar geométricamente candidatos de loop mediante
            loop                              solape global cuando sea posible y, en caso contrario,
                                              subnubes, matching ORB y RANSAC 3D-3D; la salida
                                              decide fusión, anclaje, optimización posterior, rechazo
                                              o espera.
  3P        Fusion y evidencia de land-       Completar la rama de error bajo de una LoopTask
            marks                             mediante fusión transitiva de landmarks, evidencia
                                              geométrica y de visibilidad, actualización de score,
                                              commit coordinado y dirty sets, sin modificar raw ni
                                              publicar desde el worker secundario.
  3Q        Optimizacion covisible comun      Unificar la optimización por loop y fiducial en un grafo
            por loop y fiducial               covisible común sobre SE(3), combinando restricciones
                                              temporales, fiduciales absolutas, loops relativos, fu-
                                              siones previas y covisibilidad, con validación, commit
                                              atómico y retry ante stale/rollback.
  3R        Absorbida: KFs llegados duran-    Documentar el tratamiento de KeyFrames que llegan
            te/despues de optimizacion        durante o después de una optimización. Su responsabi-
                                              lidad quedó absorbida por la continuidad y el commit
                                              de otras subfases, por lo que se conserva como parte
                                              de la evolución del diseño.
  3S        Scoring de raw MPs y fused        Centralizar el score de MapPoints raw y tracks fusiona-
            tracks                            dos, integrar evidencia positiva/negativa de geometría
                                              y visibilidad y propagar únicamente cambios incre-
                                              mentales al builder.
  3T        Arquitectura runtime,       ow-   Formalizar la arquitectura runtime, ownership, re-
            nership e invariantes             visiones e invariantes: dos workers, raw inmutable,
                                              autoridades separadas, propuestas privadas, commits
                                              breves y ausencia de locks globales largos.
  3U        RViz2 y diagrama JavaScript       Proporcionar observabilidad mediante RViz2 y un
            del flujo runtime                 diagrama JavaScript del flujo runtime, sin que ninguna
                                              herramienta visual participe en decisiones funcionales.
  3V        Regresion integral de flujos y    Ejecutar una regresión integral de los flujos principal
            observabilidad                    y secundario y comprobar que colas, commits, publi-
                                              cación y observabilidad se mantienen coherentes bajo
                                              escenarios representativos.
```

```text
  ID        Subfase                           Finalidad
  3W        Rendimiento, limites y robustez   Medir rendimiento, memoria, latencias, colas y back-
            runtime                           pressure; acotar el coste sin degradar precisión ni
                                              bloquear la ingesta principal.
  3X        Limpieza final, documentacion     Eliminar rutas legacy ya sustituidas, consolidar do-
            y handoff de Fase 3               cumentación, guardas y pruebas y dejar un handoff
                                              reproducible de la Fase 3.
```

> [!IMPORTANT]
> Validación y resultados pendientes: Al cerrar la Fase 3, incorporar una síntesis de los intentos relevantes, la evolución desde el backend anterior, pruebas de 3Q y subfases posteriores, métricas de colas/recursos, ejemplos de loops/fusiones/optimizaciones y comparativas visuales antes/después. La subfase de trabajo actual durante esta versión de la memoria es 3Q.

## 4.5 Fase 4: Fiducial visual sin Ground Truth funcional

Sustituye el fiducial simulado basado en GT por observaciones visuales reales ligadas al KeyFrame exacto que vio cada marca. El wrapper detecta tags; el servidor interpreta su geometría y conserva la autoridad global.

```text
  ID        Subfase                           Finalidad
  4A        Definición y configuración de  Definir el objeto fiducial multicara: geometría, familia
            fiduciales multicara           AprilTag 36h11, tamaño físico, object_id, tag_id por
                                           cara, pose global y transformaciones rígidas desde el
                                           objeto a cada marca.
  4B        Generación y spawn de fiducia- Generar las texturas/modelos de tags y crear automá-
            les multicara en Gazebo        ticamente en Gazebo los cubos fiduciales descritos por
                                           YAML, evitando codificar sus posiciones manualmente
                                           dentro del mundo.
  4C        Asociación exacta entre imagen Garantizar que el wrapper pueda identificar de for-
            y KeyFrame                     ma determinista qué imagen estéreo exacta produjo
                                           un nuevo KeyFrame y conservar su identidad y ti-
                                           mestamp, sin introducir detección fiducial dentro de
                                           ORB-SLAM3.
  4D        Detección de tags y estimación Detectar todas las marcas visibles únicamente cuando
            de pose en el wrapper          la imagen actual ha creado un KeyFrame y estimar
                                           camera_T_tag para cada tag_id válido mediante
                                           OpenCV, sin agrupar todavía las caras por objeto.
  4E        Contrato ROS 2 de observacio- Definir una interfaz ROS 2 compacta y explícita para
            nes fiduciales por KeyFrame    transportar, en una única publicación por KF con de-
                                           tecciones, la identidad exacta del KeyFrame y un array
                                           de observaciones planas tag_id + camera_T_tag cal-
                                           culadas por el wrapper. El mensaje no debe contener
                                           imágenes, Ground Truth, world_T_fiducial, agrupa-
                                           ción por cubo ni una pose global calculada en el dron.
```

```text
  ID        Subfase                           Finalidad
  4F        Recepción y sincronización       Hacer que orbslam3_server reciba los batches de tags y
            exacta de observaciones en el    los asocie exclusivamente al KeyFrame identificado por
            servidor                         (drone_id, map_epoch, local_keyframe_id). El orden
                                             de llegada entre orb_map_delta y el batch fiducial no
                                             debe afectar al resultado. Esta subfase no interpreta
                                             todavía qué tag pertenece a qué cubo ni calcula anchor.
                                             Su salida es una observación visual sincronizada con
                                             un KF crudo real de RawMapDatabase.
  4G        Interpretación de tags, caras y Mover toda la semántica física del fiducial al servidor:
            cubos en el servidor             conocer qué tag_id pertenece a qué object_id, la
                                             transformación object_T_tag de cada cara y la pose
                                             global conocida world_T_object. A partir de cada
                                             camera_T_tag sincronizado con un KF, construir
                                             candidatos coherentes de pose global de cámara. El
                                             wrapper seguirá enviando una lista plana de tags y no
                                             debe modificarse para agrupar cubos.
  4H        Primer anchor visual del sub- Sustituir la entrada GT del anchor fiducial por una
            mapa sin Ground Truth            restricción absoluta de cámara derivada exclusivamen-
                                             te de la observación visual de tag y de la pose global
                                             conocida del cubo. El KF que vio el tag debe ser exac-
                                             tamente el KF usado para construir world_T_local.
                                             La lógica existente de autoridad de GlobalPoseStore,
                                             hard fiducials y raw map debe conservarse.
  4I        Revisitas visuales y optimiza- Conectar las observaciones visuales posteriores al pri-
            ción fiducial                    mer anchor con la lógica de revisita ya existente. Un
                                             residual pequeño debe validarse sin crear una optimi-
                                             zación innecesaria; un residual alto y coherente debe
                                             crear una tarea de optimización fiducial prioritaria,
                                             manteniendo los mecanismos de validación, commit
                                             y rollback de la Fase 3. Los fiduciales siguen siendo
                                             restricciones absolutas y no loops.
  4J        Rechazos, inconsistencias y fun- Endurecer la cadena visual para que detecciones po-
            cionamiento degradado seguro bres, tags desconocidos, ambigüedades planares, ti-
                                             mestamps/epochs incorrectos o contradicciones entre
                                             varias caras/cubos no produzcan anchors/optimizacio-
                                             nes falsas y nunca bloqueen ORB-SLAM3 ni el trans-
                                             porte sparse-global. Esta subfase caracteriza límites
                                             y añade rechazos basados en la propia observación
                                             visual/configuración, no en GT.
```

```text
  ID        Subfase                             Finalidad
  4K        Integración multi-dron y valida-    Validar de extremo a extremo la Fase 4 con al menos
            ción completa en simulación         dos drones, varios KeyFrames, varios cubos y observa-
                                                ciones simultáneas de uno o más tags. Debe demostrar-
                                                se que la identidad de cada observación permanece ais-
                                                lada por (drone_id, map_epoch, local_keyframe_id)
                                                y que los submapas pueden anclarse/corregirse utili-
                                                zando solo visión fiducial y calibración conocida. GT
                                                puede registrarse únicamente para métricas externas
                                                posteriores.
  4L        Validación con cámara real y        Cerrar la fase con una prueba de cámara real calibrada
            cierre de Fase 4                    y fiduciales físicos que confirme que la detección no
                                                depende de artefactos de Gazebo; no se exige construir
                                                un dron físico completo.
```

> [!WARNING]
> Pendiente de completar o confirmar: Cuando esta fase se ejecute, revisar los contratos frente al código real y sustituir los huecos de diseño por nombres definitivos de mensajes, parámetros, clases, figuras y resultados.

## 4.6 Fase 5: Pose y velocidad de los drones sin Ground Truth

Elimina Ground Truth del camino funcional de pose, velocidad, generación de trayectorias y control. Combina la pose local continua de ORB-SLAM3 con correcciones globales por KeyFrame calculadas por el servidor.

```text
ID        Subfase                             Finalidad
5A        Investigación técnica y cierre de   Revisar código y documentación tras las Fases 1–4
contratos de la Fase 5              para convertir los contratos 5B–5I en especificaciones
ejecutables, fijando interfaces, frames, frecuencias y
ownership sin cambiar todavía el comportamiento
funcional.
5B        Pose local, navegación sin an-      Definir navegación en modo LOCAL_ONLY y la má-
chor y gestión de estados de lo-    quina de estados de localización, demostrando que
calización                          un dron con tracking local puede moverse aunque su
submapa todavía no esté anclado a world.
5C        Cálculo servidor de correccio-      Calcular en el servidor correcciones globales por Key-
nes globales por KeyFrame           Frame a partir de la pose local raw y la pose world
aceptada, dejando una representación versionable y
ligera para enviarla al dron.
5D        Transporte versionado de co-        Definir el transporte ROS 2 versionado de correcciones
rrecciones servidor→dron            servidor-dron, seguro frente a map_epoch o revisiones
obsoletas y sin exigir una petición-respuesta por cada
frame de ORB-SLAM3.
```

```text
  ID        Subfase                           Finalidad
  5E        Estimador embarcado de pose       Implementar un estimador ligero embarcado que com-
            local-global a frecuencia ORB     bine cada pose local nueva con la última corrección glo-
                                              bal válida, manteniendo la frecuencia de ORB-SLAM3
                                              y evitando dependencia de la latencia de red en cada
                                              ciclo.
  5F        Validación de pose contra GT      Comparar cuantitativamente pose global sin suavizar
            y experimento de suavizado        y suavizada frente a GT usado solo como métrica
                                              externa, de forma que la decisión de filtrado se apoye
                                              en evidencia y no en una preferencia previa.
  5G        Velocidad estimada, acelera-      Estimar velocidad lineal/angular a partir de la evolu-
            ción de debug y recuperación      ción de la pose local, medirla frente a GT externo y
            tras pérdida total                completar la recuperación cuando se pierden simultá-
                                              neamente pose global y tracking local.
  5H        Sustitución de Ground Truth       Sustituir sensor/GT/pose y sensor/GT/vel como en-
            en generación y control de tra-   tradas funcionales de generación y control por la pose
            yectorias                         y velocidad visuales ya validadas, manteniendo el resto
                                              de la cadena de control.
  5I        Integración final, adquisición    Realizar una prueba larga multi-dron que arranque sin
            inicial de anchor y regresión     pose global, adquiera un anchor y continúe usando po-
            multi-dron                        se y velocidad estimadas sin Ground Truth funcional,
                                              incluyendo pérdidas y recuperaciones relevantes.
```

> [!WARNING]
> Pendiente de completar o confirmar: Cuando esta fase se ejecute, revisar los contratos frente al código real y sustituir los huecos de diseño por nombres definitivos de mensajes, parámetros, clases, figuras y resultados.

## 4.7 Fase 6: Tareas y trayectorias de mapeo

Convierte un ROI de mapeo en una misión autónoma multi-dron. El servidor administra tareas y reservas Dron-Dron; cada UAV planifica localmente con estéreo/depth, estado de tracking y replanning.

```text
  ID        Subfase                           Finalidad
  6A        Contrato          de        ta-   Definir una única configuración de misión que el servi-
            rea_principal.yaml     y   con-   dor cargue antes de comenzar la autonomía. En Fase 6
            figuración de misión              la misión principal es exclusivamente construir el ma-
                                              pa sparse de todo el entorno accesible dentro del ROI;
                                              no se crea todavía ninguna tarea de densificación.
  6B        Geometría del ROI, rebanadas      Transformar el ROI validado en niveles verticales y en
            verticales y puntos nominales     un conjunto ordenado de puntos nominales por nivel
            de sección                        que sirvan como semillas de cobertura, sin convertir las
                                              aristas del cuboide en trayectorias físicas obligatorias.
```

```text
  ID        Subfase                             Finalidad
  6C        Generación inicial de tareas        Crear, antes de empezar la misión, todas las tareas
            MAP_SECTION con solape              de mapeo de todos los niveles y definir su objetivo
            deliberado                          nominal A–B–C con solape explícito entre secciones
                                                vecinas.
  6D        Contratos ROS 2 y ciclo de vida     Definir interfaces compartidas entre Servidor y Dron
            de tareas                           para representar tareas, asignación, petición de nueva
                                                tarea, progreso, finalización y error, sin mezclar la
                                                tarea de larga duración con las trayectorias locales
                                                que se usarán para ejecutarla.
  6E        Gestor de misión y cola global      Implementar en el servidor la autoridad de estado de
            de tareas en el servidor            misión: almacenar todas las tareas iniciales, mantener
                                                su lifecycle, conocer drones disponibles y entregar
                                                trabajo cuando un dron lo solicite, sin decidir todavía
                                                la métrica avanzada de asignación de 6F.
  6F        Asignación de tareas por entra-     Sustituir la selección provisional de la cola por un
            da, cercanía y continuidad          asignador que elija tareas cercanas y un sentido de
                                                ejecución adecuado, usando la posición global del dron
                                                y las dos entradas posibles de cada MAP_SECTION.
  6G        Ejecutor embarcado de tareas        Crear en el grupo Dron un ejecutor de alto nivel
            y nodo control_trayectorias         que reciba una tarea, mantenga su lifecycle local y
                                                coordine planificación, solicitud de reserva, ejecución
                                                de TrayAction, replanning y resultado sin delegar
                                                control de alta frecuencia al servidor.
  6H        Contrato de trayectorias locales    Definir una representación compartida de trayectoria
            por waypoints (x,y,z,yaw)           local propuesta al servidor y ejecutable por el dron,
                                                basada en una lista de waypoints con posición y yaw,
                                                identidad/revisión y límites suficientes para reserva y
                                                cancelación.
  6I        Extensión de lib_tray y Tra-        Hacer ejecutables las listas de waypoints sin sustituir
            yAction para trayectorias multi-    el controlador existente: lib_tray debe generar referen-
            waypoint                            cias continuas entre puntos y gen_tray/TrayAction
                                                debe evaluar el segmento correcto en cada instante,
                                                incluyendo yaw.
  6J        Lifecycle de trayectorias locales   Imponer que las tareas largas se ejecuten mediante
            cortas, cancelación y liberación    trayectorias locales de horizonte acotado, con límites
                                                configurables de distancia/duración y un lifecycle claro
                                                que permita terminar/cancelar una trayectoria sin
                                                terminar la tarea.
  6K        Percepción estéreo/depth local      Crear en el dron una percepción local y temporal
            para seguridad y espacio nave-      de obstáculos físicos a partir de estéreo/depth que
            gable                               permita decidir si el siguiente tramo es seguro, sin
                                                construir ni fusionar todavía la nube densa global de
                                                Fase 8.
  6L        Estado de tracking y soporte        Proporcionar al control_trayectorias información li-
            visual actual de ORB-SLAM3          gera y actual sobre la calidad de tracking y lo que
            para navegación                     ORB-SLAM3 está viendo para evitar movimientos/o-
                                                rientaciones que puedan hacer perder la localización.
```

```text
ID        Subfase                            Finalidad
6M        Planificación de yaw y selección   Hacer que el dron planifique explícitamente hacia dón-
de vistas perceptivamente segu-    de mirar durante el movimiento, maximizando infor-
ras                                mación útil y continuidad de tracking sin codificar
modos distintos para interior/exterior.
6N        Cobertura     adaptativa    de     Implementar       el   significado     real   de    una
MAP_SECTION           mediante     MAP_SECTION: descubrir y observar todo lo
exploración y frontiers            accesible desde su entrada hasta su salida nominal,
adaptándose a paredes, habitaciones, pasillos, geome-
tría en L y laberintos, con solape deliberado entre
tareas vecinas.
6O        Replanning incremental/rece-       Hacer que cada tarea se ejecute mediante planificación
ding horizon durante la ejecu-     de horizonte corto que se reevalúa continuamente al
ción                               descubrir nueva geometría, obstáculos o degradación
visual, cancelando de forma segura el segmento actual
y proponiendo otro cuando deja de ser válido.
6P        Cola serializada y registro de     Crear la autoridad de coordinación Dron-Dron del
reservas de trayectorias en el     servidor: recibir propuestas de trayectoria en una co-
servidor                           la, procesarlas secuencialmente, registrar una única
versión aceptada como reserva activa y liberarla inme-
diatamente al terminar/cancelar.
6Q        Detección espacial de conflictos   Rechazar una propuesta cuando su volumen barri-
Dron-Dron mediante corredores      do/corredor de seguridad intersecta la trayectoria re-
3D                                 servada o el volumen actual de otro dron, usando
una política puramente espacial y conservadora, sin
planificación temporal.
6R        Sugerencias de desvío servidor     Hacer que un rechazo Dron-Dron pueda incluir uno o
A→C→B ante conflicto multi-        varios waypoints intermedios que eviten los corredores
dron                               reservados, sin convertir al servidor en planificador de
paredes ni considerar la sugerencia una autorización
de vuelo.
6S        Tareas/comportamientos espe-       Integrar dos comportamientos que no deben confun-
ciales ANCHOR_SUBMAP y             dirse con la cobertura normal: recuperación de anclaje
GO_TO                              global de un submapa manteniendo tracking local, y
orden GO_TO(x,y,z,yaw) de máxima prioridad pen-
diente para la futura GUI.
6T        Integración autónoma multi-        Integrar toda la misión de Fase 6 y demostrar que
dron, cobertura completa del       un tarea_principal.yaml con el ROI de la casa y N
ROI y cierre de Fase 6             drones produce automáticamente el mapa sparse de
todo el entorno accesible del ROI, sin goals manuales
de mapeo, sin colisiones y sin GT funcional.
```

> [!WARNING]
> Pendiente de completar o confirmar: Cuando esta fase se ejecute, revisar los contratos frente al código real y sustituir los huecos de diseño por nombres definitivos de mensajes, parámetros, clases, figuras y resultados.

## 4.8 Fase 7: GUI 3D de operación multi-dron

Crea una GUI de escritorio propia en C++/Qt/OpenGL/ROS 2 para supervisar y operar el sistema sin convertir la interfaz en dependencia funcional del backend.

```text
ID        Subfase                           Finalidad
7A        Arquitectura, dependencias       Estudiar el workspace real posterior a Fases 3–6 y
gráficas y contratos ROS 2       cerrar la arquitectura técnica de la GUI sin imple-
mentar todavía todas las capas. Debe quedar definido
qué proceso/nodo se crea en Servidor, qué versión
de Qt/OpenGL se usa, cómo se integra rclcpp con el
event loop de Qt y cuál es la fuente canónica de cada
dato que la GUI consumirá o enviará.
7B        Ventana principal y layout ope- Construir la ventana principal con la distribución acor-
rativo                           dada: toolbar superior, gran zona central/izquierda
para viewport 3D, columna derecha con tarjetas de
drones y scroll, bloque inferior de creación de tareas e
inspector de selección.
7C        Modelo de datos y bridge ROS Implementar la frontera robusta entre ROS 2 y la
2 asíncrono                      interfaz: subscriptions/clientes actualizan estado en
memoria y el thread Qt obtiene snapshots coherentes
sin bloquear callbacks ni tocar widgets desde threads
ROS.
7D        Motor 3D, grid y cámara inter- Crear el viewport 3D propio con OpenGL, grid en
activa                           world, cámara perspectiva y controles de navegación
tipo visor 3D: orbit/rotación, pan, zoom y resize. Debe
existir una arquitectura de RenderLayer que permita
añadir datos reales sin reescribir el motor.
7E        Nube sparse, filtro visual y co- Representar eficientemente los MapPoints del mapa
lor por score                    global y añadir los dos controles de score acordados:
umbral exclusivamente visual y color por gradiente
rojo→amarillo→verde. La capa no debe modificar el
mapa ni el score del backend.
7F        Capas de drones, KeyFrames y Añadir al viewport las capas 3D de poses estimadas
fiduciales                       de drones, KeyFrames y fiduciales usando exclusiva-
mente los contratos canónicos posteriores a Fases 3–5.
Cada layer debe poder activarse/desactivarse desde la
toolbar.
7G        Visualización de la trayectoria Mostrar en el viewport la curva/recta exacta que cada
actual de cada dron              dron tiene previsto recorrer actualmente, usando la
representación canónica de trayectoria de Fase 6. No
reconstruir el futuro a partir de posiciones pasadas.
7H        Picking 3D e inspector genérico Implementar selección con ratón en el viewport. El
de entidades                     requisito mínimo es clicar un MapPoint y mostrar su
posición x,y,z en world; la infraestructura debe ser
extensible a KFs, drones, fiduciales y otras entidades
renderizadas.
```

```text
  ID        Subfase                           Finalidad
  7I        Tarjetas de drones y progreso     Conectar el panel derecho a los estados reales de dro-
            de tareas                         nes/tareas. Crear/actualizar una tarjeta por dron con
                                              nombre/ID, estado útil, tarea actual, barra de progre-
                                              so y metadata importante disponible. La lista debe
                                              escalar mediante scroll.
  7J        Creación de tareas GO_TO          Conectar el formulario de tareas a la cadena real de
            desde la GUI                      misión para que un operador elija un dron e introduz-
                                              ca (x,y,z,yaw) absolutos en world, envíe GO_TO y
                                              reciba ACK/resultado/estado sin saltarse seguridad
                                              ni coordinación.
  7K        CAPTURE_SPARSE y prepa-           Añadir al formulario las dos órdenes de captura acor-
            ración de CAPTURE_DENSE           dadas. CAPTURE_SPARSE debe ser funcional sin
                                              modificar ORB-SLAM3: viajar a (x,y,z,yaw) y espe-
                                              rar un KF creado naturalmente. CAPTURE_DENSE
                                              queda contratada/preparada para Fase 8 sin simular
                                              una reconstrucción inexistente.
  7L        Capa de nube densa y rendi-       Preparar DenseMapLayer y la infraestructura de
            miento/extensibilidad del ren-    GPU/memoria para que Fase 8 pueda entregar una
            derer                             nube densa global grande sin rediseñar la GUI. Validar
                                              rendimiento con datos sintéticos o replay no funcional.
  7M        Integración multi-dron, valida-   Integrar toda la GUI con un escenario multi-dron real
            ción visual cruzada y cierre      y demostrar que sirve simultáneamente como herra-
                                              mienta de operación y de corroboración visual de Fases
                                              3–6, sin convertirse en dependencia del pipeline. Clasi-
                                              ficar/corregir cualquier defecto en la fase propietaria
                                              antes de cerrar.
```

> [!WARNING]
> Pendiente de completar o confirmar: Cuando esta fase se ejecute, revisar los contratos frente al código real y sustituir los huecos de diseño por nombres definitivos de mensajes, parámetros, clases, figuras y resultados.

## 4.9 Fase 8: Nube densa global multi-dron

Construye una representación densa global en servidor a partir de estéreo, manteniendo subnubes ligadas a KeyFrames, productos voxelizados, reintegración tras optimizaciones y exportación reproducible.

```text
  ID        Subfase                           Finalidad
  8A        Calibración, frames, estéreo y    Cerrar calibración, intrínsecos, baseline, rectifica-
            base del backend denso            ción, extrínsecos y frames; validar escala métri-
                                              ca y crear la infraestructura de servidor den-
                                              se_map_multi/dense_map_server sobre la que se
                                              construirá la fase.
```

```text
ID        Subfase                           Finalidad
8B        Asociación exacta KeyFrame        Modificar el wrapper para que, cuando ORB-SLAM3
↔ par estéreo del wrapper         cree un KeyFrame, pueda emitir al servidor el par
izquierda/derecha exacto utilizado por el TrackSte-
reo que originó ese KF, con identidad (drone_id,
map_epoch, local_kf_id) y timestamp coherentes.
No se guardan imágenes de forma persistente.
8C        Disparidad, profundidad y Den-    Implementar en dense_map_multi la cadena servidor
seSubcloud local al KeyFrame      L/R → disparity → depth → puntos XYZRGB y
producir una DenseSubcloud canónica expresada en
el frame de cámara/KF que originó esas imágenes, sin
transformarla permanentemente a world.
8D        DenseKeyFrameDatabase         y   Crear la base canónica de subnubes densas por Key-
contratos de estado denso         Frame y las interfaces de datos que usarán las subfases
posteriores. Cada entrada debe contener el KF de re-
ferencia y geometría local, no una copia de la nube
global ni las imágenes originales. Definir además las
interfaces —aún básicas— de las dos representaciones
derivadas futuras: occupancy gruesa y fusión geomé-
trica fina.
8E        Baseline end-to-end con todos     Conectar por primera vez el flujo DenseKF completo:
los KeyFrames y visualización     generar subnube, almacenarla, colocarla con la po-
en GUI                            se global vigente y visualizarla, verificando además
que se recoloca cuando una optimización mueve su
KeyFrame.
8F        Selección de DenseKeyFrames       Reducir coste y repetición evitando construir/guardar
y eliminación de redundancia      nubes densas para KFs que aportan prácticamente la
temprana                          misma vista que un DenseKF reciente, sin eliminar ni
modificar los KFs sparse de ORB-SLAM3.
8G        Calidad de disparity, depth y     Mejorar de forma medible la calidad de cada Den-
subnubes densas                   seSubcloud antes de fusionarla: estudiar disparity/-
depth, poca textura, movimiento, bordes, oclusiones,
ruido y outliers; introducir filtros y una estimación
de confianza que permita distinguir subnubes buenas,
provisionales o rechazables sin inventar geometría.
8H        Mapa voxel global: occupancy      Construir las dos representaciones globales derivadas
gruesa y fusión geométrica fina   del denso: (1) una rejilla/voxelización gruesa del ROI
para UNKNOWN/FREE/OCCUPIED, evidencia y
cobertura, actualizable incluso desde depth que no
genera nube; y (2) un DenseFusionMap fino, sparse
por bloques/voxels observados y apto para fusión tipo
voxel/TSDF sin reservar todo el volumen fino del ROI.
8I        Reintegración incremental tras    Mantener correctos OccupancyGrid3D y DenseFusion-
cambios de pose de KeyFrames      Map cuando una optimización sparse cambia poses de
KFs. 8E ya hace que la subnube visual siga al KF; 8I
debe retirar/inutilizar su contribución antigua en los
productos fusionados y reintegrarla con la pose nueva,
preferiblemente solo en bloques afectados.
```

```text
ID        Subfase                            Finalidad
8J        Registro y fusión dense↔dense      Detectar solape entre subnubes densas de cualquier
con medida relativa entre Key-     dron, registrar geométricamente pares fiables y obtener
Frames                             una medida relativa KF_A ↔ KF_B con calidad/co-
varianza/residual. La subfase fusiona en el producto
dense derivado, pero todavía no permite que esa me-
dida mueva el grafo sparse; esa autoridad se activa en
8K.
8K        Constraints dense y optimiza-      Convertir únicamente medidas dense fiables de 8J
ción del grafo sparse              en restricciones del problema de grafo de Fase 3 y
reutilizar el mismo mecanismo de optimización/vali-
dación/commit para corregir poses de KFs. Tras el
commit, DenseKF y MapPoints derivados se mueven
por esas poses y 8I reintegra el mapa dense.
8L        Refinamiento                       Permitir que superficies densas fiables refinen la po-
dense→MapPoints sin modifi-        sición publicada de MapPoints sparse —por ejemplo,
car raw                            acercando MPs ruidosos de una pared a su superficie—
mediante una base de correcciones derivadas. Raw-
MapDatabase permanece intacta y GlobalMapBuilder
consulta estas correcciones al construir la nube sparse
global.
8M        Revalidación de fusiones y co-     Reevaluar únicamente las relaciones que pueden que-
rrecciones tras optimizaciones     dar obsoletas cuando cambia una revisión de poses:
registros/fusiones entre varios KFs, constraints den-
se, correcciones MP↔dense y bloques fusionados. Las
relaciones puramente locales dentro del mismo KF
deben sobrevivir por construcción salvo que cambie el
raw/observación que las originó.
8N        Análisis global de cobertura/-     Analizar el ROI después/durante la misión spar-
calidad y necesidades de densi-    se+dense para localizar regiones sin cobertura, po-
ficación                           co densas, de baja confianza, con dobles superficies
o incoherencias, y producir necesidades geométricas
estructuradas que el gestor de tareas de Fase 6 conver-
tirá/asignará como tareas. dense_map_multi detecta
el problema; no decide qué dron lo ejecuta.
8O        Captura densa estacionaria de      Implementar la ejecución de una captura dense HQ
alta calidad desde topics de cá-   cuando una tarea de Fase 6 pide densificar/reparar: el
mara                               dron llega, se detiene/estabiliza, y el servidor consume
directamente varios pares L/R de los topics normales
—sin pasar por la creación de KF— para producir
una subnube/captura local de alta calidad mediante
combinación robusta.
8P        Registro de capturas HQ, recap-    Integrar capturas HQ de forma segura, permitiendo
tura de DenseKF y reparto por      sustituir una subnube deficiente asociada a un Den-
patches                            seKF o registrar/dividir una captura de una zona sin
KeyFrame adecuado en patches rígidos.
```

```text
  ID        Subfase                           Finalidad
  8Q        Uso           de          occu-   Usar sparse, dense y occupancy en la planificación
            pancy+dense+sparse          en    manteniendo comprobación local de depth como auto-
            planificación y comprobación      ridad de seguridad, especialmente antes de atravesar
            local de profundidad              direcciones todavía desconocidas.
  8R        Rendimiento, memoria, red, co-    Medir y acotar el coste real de la Fase 8 en dron/red/-
            las y decisión de compresión      servidor. Mantener al dron ligero, garantizar que dense
                                              no bloquea sparse/control, dimensionar colas y mapas,
                                              y decidir con evidencia si hace falta compresión de
                                              imágenes/transporte u otras optimizaciones.
  8S        Persistencia, exportación y me-   Definir y validar cómo se guarda/exporta el producto
            tadatos del mapa denso            final de Fase 8 y la metadata mínima para reprodu-
                                              cir qué revisión/calibración/parámetros lo generaron,
                                              sin convertir imágenes originales en parte del alma-
                                              cenamiento permanente ni duplicar innecesariamente
                                              raw+global.
  8T        Integración final, regresión      Validar de extremo a extremo la estrategia híbrida
            multi-dron y cierre de Fase 8     acordada: misión sparse que genera dense oportunista,
                                              optimizaciones que recolocan/reintegran, cooperación
                                              dense↔sparse, occupancy para navegación, análisis
                                              de huecos, tareas correctivas estacionarias y export
                                              final. Corroborar explícitamente que Fases 3–7 siguen
                                              correctas; si algo se ve mal por una fase anterior, volver
                                              a ella y arreglarla antes de cerrar.
```

> [!WARNING]
> Pendiente de completar o confirmar: Cuando esta fase se ejecute, revisar los contratos frente al código real y sustituir los huecos de diseño por nombres definitivos de mensajes, parámetros, clases, figuras y resultados.

## 4.10 Fase 9: integración final, hardening y mejoras

La Fase 9 se reserva deliberadamente hasta disponer del sistema completo. No se fija todavía una numeración oficial de subfases para evitar convertir en requisito obligatorio mejoras cuya necesidad solo puede conocerse después de integrar y medir las Fases 1–8. Entre los bloques candidatos se encuentran la exportación estable del mapa sparse con KeyFrames, MapPoints, descriptores y metadatos; herramientas de conversión de nube densa a malla; integración con un flujo de slicing que permita generar G-code cuando la geometría sea adecuada; pruebas de carga y robustez; nuevos escenarios; y mejoras específicas que aparezcan al observar el comportamiento conjunto. También se estudiarán como posibles extensiones la detección y exclusión de personas u objetos dinámicos, el tratamiento de espejos, reflejos y cristales, condiciones de iluminación difíciles y otras fuentes de fallo visual.

> [!WARNING]
> Pendiente de completar o confirmar: Definir las subfases definitivas de Fase 9 únicamente después de cerrar Fases 1–8. Mantener como candidatas, no como compromisos cerrados, las tareas de hardening, exportación sparse, mallado/postprocesado, fabricación 3D, escenas dinámicas y superficies reflectantes.

## 4.11 Actualización de la memoria al cerrar una subfase

Para cada bloque importante se seguirá el mismo criterio documental:

1. explicar el problema y el contrato previsto;
2. describir la implementación finalmente utilizada;
3. registrar alternativas o intentos relevantes y justificar los cambios de diseño;
4. añadir diagramas o capturas que permitan entender el flujo;
5. presentar la prueba de cierre, parámetros y métricas;
6. discutir fallos observados y limitaciones;
7. actualizar la trazabilidad con requisitos y capítulos posteriores.

> [!WARNING]
> Pendiente de completar o confirmar: Añadir al final del proyecto un cronograma real con fechas, hitos, desviaciones y dedicación aproximada por fase. No inventar fechas retrospectivas que no hayan sido registradas.

---

[← Capítulo 3: Requisitos y metodología](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-3-‐-Requisitos-y-metodología) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 5: Arquitectura del sistema →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-5-‐-Arquitectura-del-sistema)
