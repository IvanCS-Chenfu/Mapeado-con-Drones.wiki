# Capítulo 12 ‐ Diseño experimental y validación

[← Capítulo 11: Reconstrucción densa global multi-dron](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-11-‐-Reconstrucción-densa-global-multi-dron) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 13: Resultados y discusión →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-13-‐-Resultados-y-discusión)

---

## 12.1 Principios de validación

La validación se realizará principalmente en simulación y debe separar tres tipos de evidencia: pruebas deterministas de componentes, integración en Gazebo y análisis visual/cuantitativo de los resultados. Cuando se utilice Ground Truth, su papel será exclusivamente el de referencia externa para medir error o reproducir un fiducial simulado durante el desarrollo; no se utilizará para construir el resultado que se pretende evaluar. Cada experimento deberá registrar versiones de paquetes, YAML, escenario, número de drones, configuración de cámaras y condición inicial. Los scripts de build, lanzamiento, reducción de logs y monitorización de recursos forman parte de la reproducibilidad del proyecto.

## 12.2 Preguntas de evaluación

La evaluación final deberá responder, al menos, a las siguientes preguntas:

¿Puede el UAV seguir trayectorias suficientemente suaves y precisas para mantener percepción visual estable? ¿El mapa sparse global mantiene submapas, anchors, loops y fusiones coherentes entre varios drones? ¿La optimización reduce inconsistencias sin modificar raw ni introducir saltos o estados parciales inválidos? ¿La pose y velocidad estimadas permiten sustituir GT en el control? ¿El sistema conserva funcionalidad al degradar las cámaras hacia prestaciones de bajo coste? ¿La planificación cubre el ROI accesible y evita obstáculos/conflictos Dron-Dron? ¿La GUI representa el estado sin alterar el comportamiento funcional? ¿La nube densa mantiene consistencia cuando cambian las poses de KeyFrames? ¿Cómo cambia el tiempo de mapeo y el coste del servidor al aumentar el número de drones? ¿Puede exportarse el mapa sparse y/o dense y recuperarse posteriormente de forma reproducible?

## 12.3 Escenarios

El escenario base es el exterior de una vivienda en Gazebo. Las pruebas posteriores deberán incorporar geometrías suficientemente diferentes para evitar que todas las conclusiones dependan de un único mundo. La planificación está diseñada para poder probar también pasillos, interiores, formas en L o laberintos si se dispone de modelos adecuados y redistribuibles.

> [!WARNING]
> Pendiente de completar o confirmar: Seleccionar y documentar los escenarios finales, origen/licencia de cada modelo, dimensiones del ROI y zonas accesibles. Añadir un plano o vista superior de cada escenario con los fiduciales y regiones relevantes.

## 12.4 Plan de pruebas por bloque

### 12.4.1 Control y trayectorias

Se medirán referencia y estado real para movimientos punto-a-punto, perfiles trapezoidales y trayectorias elípticas. Se registrarán error de posición/orientación, overshoot cuando proceda, tiempo de establecimiento, saturaciones y pérdida de estabilidad.

### 12.4.2 Mapa sparse global

Se ensayarán múltiples drones, cambios de map epoch, primer anchor, revisitas fiduciales, candidatos BoW, loops aceptados/rechazados, fusión, optimización y backpressure. La validación debe comprobar tanto el resultado geométrico como invariantes de arquitectura: raw inmutable, un único worker secundario activo y ausencia de commits parciales.

### 12.4.3 Fiduciales visuales

Se variarán distancia, ángulo, número de caras visibles, resolución, iluminación y ruido. El GT de Gazebo puede utilizarse únicamente para calcular el error de la estimación visual.

### 12.4.4 Pose/velocidad sin GT

Se comparará la salida funcional con GT sincronizado como referencia externa. Se estudiarán transiciones LOCAL_ONLY/global, correcciones después de optimización, pérdida de tracking, recuperación y ejecución del mismo controlador con la nueva fuente de estado.

### 12.4.5 Tareas y coordinación

Se ejecutarán escenarios con N drones cubriendo el ROI, obstáculos descubiertos durante el vuelo y propuestas de trayectorias en conflicto. Se registrarán replanning, reservas aceptadas/rechazadas, tiempo o distancia adicional por coordinación y zonas inaccesibles.

### 12.4.6 Reconstrucción densa

Se evaluarán disparity/depth, calidad de subnubes, redundancia, reintegración, registro, occupancy, huecos y capturas HQ. Si no existe ground truth denso, las conclusiones deberán apoyarse en métricas internas, consistencia entre vistas y comparaciones controladas sin afirmar una precisión absoluta no medida.

## 12.5 Experimento de cámara de bajo coste

Una prueba específica degradará las cámaras simuladas hasta una configuración próxima a un módulo económico seleccionado a partir de especificaciones reales. La comparación deberá mantener el resto de condiciones constantes para aislar el efecto del sensor. Como mínimo, se registrarán:

- resolución y FPS;
- campo de visión y baseline estéreo;
- tasa/estabilidad de tracking;
- número de KFs/MPs y calidad de asociaciones;
- error de pose frente a GT externo;
- densidad/calidad de depth si dense está activo;
- carga computacional y ancho de banda aproximado de imagen.

> [!IMPORTANT]
> Validación y resultados pendientes: Elegir el módulo concreto de referencia y diseñar la matriz de configuraciones nominal/económica. No introducir valores de una ESP32-CAM o equivalente hasta verificarlos en documentación real del hardware.

## 12.6 Métricas

**Tabla 12.1: Métricas previstas de evaluación.**

```text
    Métrica                        Interpretación
    Error de seguimiento           Diferencia temporal entre referencia de trayectoria y estado
                                   medido/estimado.
    Error de pose visual           Diferencia entre pose funcional y GT sincronizado utilizado
                                   únicamente como referencia externa.
    Consistencia entre submapas    Discrepancia entre regiones o transformaciones que represen-
                                   tan la misma geometría.
    Residual de restricciones      Error de fiduciales/loops antes y después de una optimización
                                   según la formulación final.
    Fusiones correctas/incorrec-   Tracks aceptados, stale/rollback y asociaciones problemáticas
    tas                            revisadas.
    Cobertura sparse/dense         Fracción o volumen del ROI observado según la definición
                                   final de occupancy/cobertura.
```

```text
    Métrica                       Interpretación
    Densidad y continuidad        Cantidad/distribución de geometría y presencia de huecos o
                                  dobles superficies.
    Tiempo de reconstrucción      Tiempo requerido para completar un criterio de misión con n
    T (n)                         drones.
    Escalabilidad computacional   CPU, memoria, latencia por etapa, profundidad de colas y
                                  número de drones procesables.
    Coste de comunicación         Tasa/tamaño de deltas, imágenes y datos dense cuando se
                                  active el transporte correspondiente.
    Robustez de cámara            Cambios de tracking, pose, loops y dense al reducir prestacio-
                                  nes del sensor.
```

Para comparar el tiempo con distinto número de drones se puede utilizar

$$
S(n)=\frac{T(1)}{T(n)},
$$

y la eficiencia paralela

$$
E(n)=\frac{S(n)}{n}.
$$

Un *speedup* elevado no constituye por sí solo un buen resultado si la cobertura o la coherencia disminuyen; las comparaciones deben imponer criterios de calidad equivalentes.

## 12.7 Recursos y observabilidad

Las herramientas del proyecto permiten registrar CPU, memoria RSS y PSI, reducir logs y separar eventos de interés. En Fase 3 y Fase 8 se medirán especialmente tiempos de cola, solver, RANSAC, commits, publicación y transporte de imágenes. La observabilidad deberá compararse activada/desactivada para comprobar que no modifica el resultado funcional.

## 12.8 Repeticiones y análisis estadístico

Cada configuración relevante se repetirá un número suficiente de veces para distinguir variabilidad de simulación de cambios causados por el método. No se fija el número a priori en esta memoria porque depende de la estabilidad observada y del coste de las ejecuciones. Se conservarán todos los intentos relevantes, incluidos los fallidos, para que las conclusiones no seleccionen únicamente ejecuciones favorables.

> [!WARNING]
> Pendiente de completar o confirmar: Fijar número de repeticiones, semillas si existen fuentes aleatorias, criterio de descarte de ejecuciones inválidas y tratamiento estadístico final después de las pruebas piloto.

## 12.9 Criterios de cierre y trazabilidad

La versión final incluirá una matriz requisito–experimento–resultado. Cada requisito funcional de la tabla 3.1 deberá apuntar a una prueba concreta o quedar identificado como limitación/trabajo futuro.

> [!WARNING]
> Pendiente de completar o confirmar: Crear la matriz final de trazabilidad con IDs de experimentos, figuras/tablas de resultados y conclusión PASS/PARCIAL/NO CUMPLIDO razonada para cada requisito.

---

[← Capítulo 11: Reconstrucción densa global multi-dron](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-11-‐-Reconstrucción-densa-global-multi-dron) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 13: Resultados y discusión →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-13-‐-Resultados-y-discusión)
