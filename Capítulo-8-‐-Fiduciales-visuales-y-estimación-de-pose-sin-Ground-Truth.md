# Capítulo 8 ‐ Fiduciales visuales y estimación de pose sin Ground Truth

[← Capítulo 7: Mapeado sparse global, asociación, fusión y optimización](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-7-‐-Mapeado-sparse-global,-asociación,-fusión-y-optimización) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 9: Asignación de tareas y planificación cooperativa →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-9-‐-Asignación-de-tareas-y-planificación-cooperativa)

---

## 8.1 Objetivo conjunto de las Fases 4 y 5

Las Fases 4 y 5 eliminan dos dependencias de simulación que se aceptan temporalmente durante el desarrollo: el fiducial basado en Ground Truth y la pose/velocidad GT utilizadas por el control. La primera reemplaza la observación absoluta simulada por detección visual de marcas; la segunda transforma la pose local de ORB-SLAM3 y las correcciones del servidor en un estado utilizable por navegación y control. El objetivo final no es eliminar el topic de GT del simulador, sino impedir que participe en el camino funcional. Podrá mantenerse para debug o para medir error externo.

## 8.2 Diseño del fiducial multicara

La arquitectura prevista utiliza objetos fiduciales estáticos con varias caras marcadas. Cada objeto tiene un object_id; cada cara habilitada posee un tag_id distinto y una transformación rígida conocida respecto al centro del objeto. La familia baseline es AprilTag 36h11. El servidor conoce la pose global del objeto y la geometría de sus caras. El wrapper no interpreta cubos ni calcula una pose world: solo detecta cada tag y estima la transformación cámara-tag.

> [!NOTE]
> Figura/diagrama pendiente: Añadir un esquema del cubo fiducial con los frames object/tag y la convención de ejes. Incluir una captura del modelo en Gazebo y, en el cierre de Fase 4, una fotografía/ensayo con tags físicos si se realiza la validación de cámara real prevista.

## 8.3 Asociación exacta con el KeyFrame

La observación fiducial debe corresponder a la misma imagen que produjo un KeyFrame de ORB-SLAM3. El wrapper necesita detectar de forma determinista si la pareja estéreo entregada a TrackStereo() ha creado un nuevo KF y, en ese caso, conservar keyframe_id, frame_id y timestamp. Solo entonces ejecuta el detector sobre la imagen izquierda exacta. Esta regla evita asociar un tag observado en un frame arbitrario con la pose de otro KF. La identidad enviada al servidor utiliza (drone_id, map_epoch, local_keyframe_id) y debe ser robusta frente al orden relativo de llegada entre el delta del mapa y el batch fiducial.

## 8.4 Detección y estimación planar

La detección se implementará mediante las funciones AprilTag/ArUco de OpenCV. Para cada marca válida se estima camera_T_tag; la pose planar se resolverá mediante solvePnP y/o IPPE_SQUARE, comparando la estabilidad de las soluciones cuando exista ambigüedad. El mensaje ROS 2 de observación debe ser compacto: identidad del KF y un array de pares tag_id+camera_T_tag. No transporta imágenes, Ground Truth, pose global del objeto ni agrupación por cubo.

> [!IMPORTANT]
> Validación y resultados pendientes: Documentar precisión y tasa de detección frente a distancia, ángulo, iluminación, resolución y ruido de cámara. Incluir criterios de rechazo de detecciones ambiguas o con error reproyectado elevado.

## 8.5 Cálculo del anchor visual

Con la pose global del objeto y la transformación de la cara conocidas por el servidor, la geometría prevista es

$$
{}^{W}T_{tag} = {}^{W}T_{object}\,{}^{object}T_{tag},
$$

$$
{}^{W}T_{camera} = {}^{W}T_{tag}\left({}^{camera}T_{tag}\right)^{-1},
$$

$$
{}^{W}T_{local} = {}^{W}T_{camera}\left({}^{local}T_{camera}\right)^{-1}.
$$

El último término ancla el submapa local al marco `world` utilizando exactamente el KF que vio el tag. Las observaciones posteriores se convierten en revisitas y reutilizan la infraestructura de optimización de la Fase 3.

## 8.6 Robustez del fiducial

El pipeline debe rechazar tags desconocidos, epochs/timestamps inconsistentes, observaciones planares ambiguas o contradicciones entre varias caras. Un fallo del detector no puede bloquear el transporte sparse ni el tracking de ORB-SLAM3. Si se observan varias caras u objetos, el servidor dispone de redundancia para comprobar coherencia.

## 8.7 Pose local disponible antes del anchor

No disponer de una transformación a world no implica que el dron deba quedar inmóvil. ORB-SLAM3 produce una pose local continua dentro de su submapa. La Fase 5 define un estado LOCAL_ONLY en el que el UAV puede realizar movimientos relativos mientras busca una referencia global. Cuando aparece un anchor, el sistema incorpora la corrección world sin invalidar la trayectoria local que ya se estaba ejecutando de forma compatible.

## 8.8 Corrección global por KeyFrame

Para un KF del que se conocen pose local raw y pose global corregida, se define

$$
C_{KF} = {}^{W}T_{KF}\left({}^{L}T_{KF}\right)^{-1}.
$$

El servidor calcula y versiona estas correcciones utilizando el dato raw y el estado global derivado, almacenados respectivamente en `RawMapDatabase` y `GlobalPoseStore`. El dron mantiene un cache local y puede aplicar la última corrección válida a poses locales nuevas:

$$
{}^{W}T_{camera}(t)=C_{KF}\,{}^{L}T_{camera}(t).
$$

Si el controlador utiliza el frame del cuerpo, la transformación extrínseca cámara-cuerpo permite obtener su pose global. Esta operación es ligera y no requiere un round-trip por frame.

## 8.9 Versionado y cambios tras optimización

Una optimización puede modificar W TKF y, por tanto, ecuación (8.4). El transporte servidor-dron debe incluir identidad de submapa y revisión suficiente para rechazar correcciones antiguas. El estimador embarcado no modifica el mapa interno de ORB-SLAM3: únicamente transforma la salida local para producir estado global.

## 8.10 Velocidad sin GT

La velocidad funcional se estimará a partir de la evolución temporal de la pose local de ORB-SLAM3. No se debe derivar directamente una pose global que pueda cambiar de forma discontinua cuando el servidor aplica una nueva corrección. La aceleración puede mantenerse como señal de debug si resulta útil, pero no constituye un sensor requerido por la arquitectura.

> [!WARNING]
> Pendiente de completar o confirmar: Definir la estimación discreta de velocidad, filtrado y tratamiento de timestamps. Documentar la decisión sobre suavizado de pose únicamente después de comparar error y retardo entre salida raw y suavizada.

## 8.11 Pérdidas de localización y recuperación

La Fase 5 distingue varios casos:

- sin anchor pero con tracking local: navegación relativa permitida;
- pérdida de pose global durante una trayectoria absoluta: cancelar/interrumpir esa trayectoria y continuar en local si ORB sigue válido;
- pérdida simultánea de global y tracking local: no declarar pose válida; detener navegación normal y entrar, si se valida, en una recuperación ciega muy limitada basada en un buffer corto del último estado/movimiento;

- recuperación de tracking: abortar inmediatamente la maniobra ciega y no reanudar automáticamente la trayectoria anterior;
- nuevo loop/anchor global: recuperar world aunque no se observe necesariamente otro fiducial.

> [!IMPORTANT]
> Validación y resultados pendientes: Comparar las variantes de recuperación ciega propuestas, fijar límites espaciales/temporales y demostrar que el sistema no continúa una navegación normal fingiendo que posee una pose válida.

## 8.12 Sustitución final en el controlador

Una vez validadas pose y velocidad estimadas, gen_tray y control_calcular_fuerzas sustituyen sensor/GT/pose y sensor/GT/vel por la nueva fuente visual. El resto de la cadena de la Fase 1 debe conservarse en la medida posible, evitando rediseñar el controlador para compensar errores que pertenecen al estimador.

> [!IMPORTANT]
> Validación y resultados pendientes: Añadir una prueba larga multi-dron en la que los UAV arranquen sin pose global, se muevan localmente, adquieran anchor y continúen con pose/velocidad estimadas. Mostrar error frente a GT solo como métrica externa y repetir una trayectoria de Fase 1 para comparar el efecto del cambio de fuente de estado.

---

[← Capítulo 7: Mapeado sparse global, asociación, fusión y optimización](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-7-‐-Mapeado-sparse-global,-asociación,-fusión-y-optimización) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 9: Asignación de tareas y planificación cooperativa →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-9-‐-Asignación-de-tareas-y-planificación-cooperativa)
