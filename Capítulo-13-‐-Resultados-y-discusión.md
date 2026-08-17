# Capítulo 13 ‐ Resultados y discusión

[← Capítulo 12: Diseño experimental y validación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-12-‐-Diseño-experimental-y-validación) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 14: Aplicaciones y posibilidades derivadas →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-14-‐-Aplicaciones-y-posibilidades-derivadas)

---

## 13.1 Control y seguimiento de trayectorias

> [!IMPORTANT]
> Validación y resultados pendientes: Incluir tablas y gráficas de seguimiento de GenTrayPol3, GenTrayVelTrap y GenTrayElipse; parámetros del controlador; errores; saturaciones; y efecto de la orientación de cámaras si finalmente se incorpora pitch.

## 13.2 Mapa sparse global

> [!IMPORTANT]
> Validación y resultados pendientes: Mostrar crecimiento del mapa, epochs, anchors, loops, tracks fusionados y score. Añadir capturas RViz2 comparables y una tabla de eventos relevantes por escenario.

## 13.3 Optimización y coherencia

> [!IMPORTANT]
> Validación y resultados pendientes: Comparar error/residual antes y después de optimización fiducial y por loop. Incluir casos ACCEPT/REJECT/STALE, tiempo del solver, número de KFs de ventana, dirty sets y rollback si ocurre.

## 13.4 Fiduciales visuales

> [!IMPORTANT]
> Validación y resultados pendientes: Presentar precisión de camera_T_tag/world_T_camera, detecciones/rechazos y comportamiento con múltiples caras, distancia, ángulo y cámara económica.

## 13.5 Pose y velocidad sin GT funcional

> [!IMPORTANT]
> Validación y resultados pendientes: Comparar pose/velocidad estimadas contra GT externo, transiciones local-global, efecto de correcciones, pérdida/recuperación y comportamiento del controlador usando la nueva fuente.

## 13.6 Cobertura, tareas y prevención de colisiones

> [!IMPORTANT]
> Validación y resultados pendientes: Documentar tareas generadas, cobertura del ROI, frontiers, replanning, reservas y conflictos Dron-Dron. Añadir una figura de trayectorias finales por dron y estadísticas de propuestas aceptadas/rechazadas.

## 13.7 GUI y operación

> [!IMPORTANT]
> Validación y resultados pendientes: Añadir capturas definitivas, FPS/render, coste de recursos y evidencia de GO_TO/CAPTURE_SPARSE/CAPTURE_DENSE según el estado final.

## 13.8 Reconstrucción densa

> [!IMPORTANT]
> Validación y resultados pendientes: Presentar disparity/depth, subnubes, mapa voxel, reintegración tras optimizaciones, capturas HQ, cobertura, calidad visual y coste. Incluir comparación con dense deshabilitado.

## 13.9 Escalabilidad multi-dron

> [!IMPORTANT]
> Validación y resultados pendientes: Comparar T (n), speedup, eficiencia, CPU, memoria, profundidad de colas y ancho de banda con diferentes números de drones. Identificar el cuello de botella observado en el servidor.

## 13.10 Impacto de cámaras de bajo coste

> [!IMPORTANT]
> Validación y resultados pendientes: Comparar la configuración nominal con la cámara económica simulada. Discutir qué degradaciones son aceptables y hasta qué punto respaldan o limitan la filosofía de muchos drones baratos.

## 13.11 Exportación y reutilización

> [!IMPORTANT]
> Validación y resultados pendientes: Demostrar guardado/carga de mapa sparse y dense. Si se implementa relocalización desde un mapa exportado, documentar el experimento. Si Fase 9 incluye malla/slicing, añadir el resultado del postprocesado.

## 13.12 Discusión global

La discusión final debe relacionar resultados con objetivos y requisitos, explicar anomalías y distinguir limitaciones de algoritmo, simulación, sensor y hardware. También deberá analizar los compromisos introducidos por centralización y bajo coste: aumentar el número de agentes solo es ventajoso mientras el servidor y la comunicación puedan absorber la carga y la calidad visual sea suficiente.

> [!WARNING]
> Pendiente de completar o confirmar: Escribir la discusión global una vez cerrados los experimentos. Evitar limitarse a describir las figuras: interpretar por qué se producen los resultados, qué decisiones de diseño quedan justificadas y cuáles deberían cambiarse.

---

[← Capítulo 12: Diseño experimental y validación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-12-‐-Diseño-experimental-y-validación) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 14: Aplicaciones y posibilidades derivadas →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-14-‐-Aplicaciones-y-posibilidades-derivadas)
