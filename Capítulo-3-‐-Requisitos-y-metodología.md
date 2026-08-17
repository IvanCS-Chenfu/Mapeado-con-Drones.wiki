# Capítulo 3 ‐ Requisitos y metodología

[← Capítulo 2: Antecedentes y estado del arte](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-2-‐-Antecedentes-y-estado-del-arte) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 4: Planificación y desarrollo por fases →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-4-‐-Planificación-y-desarrollo-por-fases)

---

## 3.1 Metodología de desarrollo

El proyecto se desarrolla de forma incremental y se divide en fases y subfases con dependencias explícitas. Cada subfase persigue una salida comprobable antes de añadir complejidad nueva. La secuencia general combina: definición de contratos, implementación, compilación, prueba determinista cuando resulta posible, simulación, observación de logs/visualizadores y actualización de documentación. El capítulo 4 presenta la descomposición completa. Esta estructura no pretende que la memoria final sea un diario cronológico: sirve para mantener trazabilidad entre decisiones, módulos y pruebas. Los capítulos técnicos agrupan las subfases por función para ofrecer una lectura académica coherente.

## 3.2 Principios transversales de diseño

1. Agente embarcado ligero. El dron realiza percepción y control local, pero la fusión, optimización y reconstrucción global se concentran en el servidor.
2. Percepción funcional exclusivamente visual. El sistema final debe funcionar con dos cámaras, sin GPS ni IMU.
3. Ground Truth restringido. GT puede emplearse para desarrollo inicial, fiducial simulado, debug o métrica externa, pero no como autoridad del mapa, de la nube densa o de la pose funcional final.
4. Raw inmutable. Los datos locales de ORB-SLAM3 no se reescriben para introducir correcciones globales.
5. Identidad explícita. Un submapa se identifica por (drone_id, map_epoch) y un KF por (drone_id, map_epoch, local_kf_id).
6. Autoridades separadas. Poses globales, covisibilidad, score, fusiones y vista pública tienen propietarios definidos y revisiones independientes.
7. Cálculo largo fuera de locks. La geometría y la optimización trabajan sobre snapshots privados y solo realizan commits breves y validados.
8. Observabilidad no funcional. RViz2, gráficas y visualizadores ayudan a diagnosticar, pero no participan en decisiones del pipeline.
9. Sparse y dense independientes. El mapa denso complementa al sparse y puede desactivarse sin invalidar la localización global.

## 3.3 Requisitos funcionales

**Tabla 3.1: Requisitos funcionales de alto nivel.**

```text
  ID          Requisito                                          Verificación prevista
  RF-01       Crear y controlar uno o varios cuadricópteros      Seguimiento de trayectorias y prue-
              en Gazebo mediante actuación por motor y           bas multi-dron.
              trayectorias temporales.
  RF-02       Ejecutar ORB-SLAM3 estéreo localmente y            Topics del wrapper, snapshots y re-
              transmitir pose local y mapa incremental.          play.
  RF-03       Mantener la identidad de cada submapa me-          Pruebas con varios drones y cam-
              diante (drone_id, map_epoch).                      bios de epoch.
  RF-04       Conservar datos raw separados de las correc-       Tests de invariantes y ausencia de
              ciones globales.                                   escrituras raw durante optimizació-
                                                                 n/fusión.
  RF-05       Anclar submapas al marco world mediante fi-        Comparación con GT solo como mé-
              duciales visuales conocidos.                       trica externa y pruebas de revisita.
  RF-06       Proponer y validar relaciones visuales entre       Registro de candidatos, inliers, re-
              regiones mediante BoW y geometría.                 chazos y falsos positivos.
  RF-07       Fusionar landmarks redundantes de forma tran-      Tests de tracks, rollback y consis-
              sitiva y mantener score/evidencia.                 tencia de la nube publicada.
  RF-08       Optimizar poses mediante un backend común          Reducción de errores definidos, vali-
              para restricciones absolutas y relativas.          dación, commit/rollback y pruebas
                                                                 de regresión.
  RF-09       Publicar un mapa sparse global coherente y         Visualización, persistencia y prue-
              exportable con datos suficientes para reutiliza-   ba posterior de carga/relocalización
              ción.                                              cuando se implemente.
  RF-10       Estimar pose y velocidad funcionales sin usar      Comparación externa contra GT y
              GT como entrada del control.                       prueba del controlador con estima-
                                                                 ción visual.
  RF-11       Generar tareas de mapeo y planificar localmen-     Cobertura del ROI, conflictos, can-
              te trayectorias seguras con replanning.            celaciones y recuperación.
  RF-12       Evitar conflictos Dron-Dron mediante reservas      Escenarios con corredores que se
              espaciales gestionadas por el servidor.            intersectan.
  RF-13       Proporcionar una GUI 3D propia para super-         Prueba de capas, picking, tarjetas
              visión y envío de tareas.                          y acciones.
  RF-14       Generar opcionalmente una reconstrucción den-      Nubes por KF, reintegración, cober-
              sa global en servidor.                             tura y exportación.
  RF-15       Permitir desactivar la cadena dense mantenien-     Ejecución equivalente del pipeline
              do funcional el mapa sparse.                       sparse con dense deshabilitado.
  RF-16       Exportar el producto denso y habilitar postpro-    Carga del fichero exportado, ma-
              cesado hacia malla; estudiar un flujo posterior    llado y prueba de herramienta de
              hacia fabricación 3D.                              slicing si entra finalmente en Fase
                                                                 9.
```

## 3.4 Requisitos no funcionales y restricciones

- Desarrollo principal en C++ sobre Ubuntu 22.04.5 y ROS 2 Iron.
- Simulación principal en Gazebo Classic 11.10.2.
- Dos cámaras por dron como sensores funcionales de percepción; sin IMU y sin GPS.
- Arquitectura centralizada y sin comunicación directa Dron-Dron.
- El control de alta frecuencia no debe depender de una petición al servidor por cada frame.
- Las colas deben permanecer acotadas y el flujo principal no debe esperar a solver, RANSAC o visualizadores.
- Los datos y parámetros deberán quedar versionados y documentados para permitir reproducibilidad.
- La arquitectura debe poder evaluar un número creciente de drones hasta que el hardware del servidor establezca el límite práctico.
- Las decisiones orientadas al bajo coste no deben lograrse ocultando una degradación de precisión; cualquier compromiso deberá medirse.

## 3.5 Trazabilidad entre objetivos y fases

**Tabla 3.2: Relación principal entre bloques del proyecto y fases de desarrollo.**

```text
Bloque                      Fases relacionadas
Simulación, trayectoria y   Fase 1; eliminación posterior de GT en Fase 5.
control
Separación de desplie-      Fase 2.
gues
Mapa sparse, asociación,    Fase 3.
fusión y optimización
Fiduciales visuales         Fase 4.
Pose y velocidad sin GT     Fase 5.
Misión, planificación y     Fase 6.
coordinación
Interfaz operacional        Fase 7.
Nube densa y cobertura      Fase 8.
Hardening, exportacio-      Fase 9.
nes y extensiones finales
```

## 3.6 Política de documentación incremental

La memoria se construye en paralelo al proyecto. El texto de arquitectura, contratos e invariantes se redacta desde que una decisión está suficientemente definida. Las figuras de implementación, parámetros definitivos, pruebas, gráficas y discusión se completan cuando la fase correspondiente produce evidencia real. Durante el desarrollo, los huecos se muestran como recuadros amarillos mediante el modo drafttrue; estos recuadros se eliminan automáticamente en la versión de entrega con draftfalse.

> [!WARNING]
> Pendiente de completar o confirmar: Al final del proyecto, revisar toda la memoria para convertir expresiones de diseño en descripción de implementación cuando corresponda, eliminar recuadros resueltos y comprobar que cada requisito funcional queda enlazado con una prueba o resultado concreto.

---

[← Capítulo 2: Antecedentes y estado del arte](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-2-‐-Antecedentes-y-estado-del-arte) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 4: Planificación y desarrollo por fases →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-4-‐-Planificación-y-desarrollo-por-fases)
