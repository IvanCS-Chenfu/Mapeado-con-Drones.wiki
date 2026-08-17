# Mapeado con Drones

## Reconstrucción colaborativa de entornos mediante SLAM multidrón y optimización de trayectorias

**Trabajo Fin de Grado — Grado en Ingeniería Electrónica, Robótica y Mecatrónica (MRA)**  
**Autor:** Iván Calvo Santos  
**Tutores:** Cipriano Galindo Andrades y Javier González Monroy  
**Universidad de Málaga — Escuela de Ingenierías Industriales**

Este proyecto desarrolla una arquitectura cooperativa para el mapeado y la reconstrucción tridimensional de entornos mediante múltiples vehículos aéreos no tripulados simulados. Cada UAV ejecuta ORB-SLAM3 en configuración estéreo y utiliza únicamente dos cámaras como sensores funcionales de percepción, sin depender de GPS ni IMU. El servidor central mantiene la representación global, relaciona submapas, aplica optimización y fusión, coordina tareas y puede generar una reconstrucción densa opcional.

> [!NOTE]
> La Wiki sigue la organización de la memoria del TFG. Los avisos de contenido pendiente se mantienen explícitamente para distinguir entre implementación cerrada, diseño previsto y resultados todavía no obtenidos.

## Índice principal

- [1. Introducción](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-1-‐-Introducción)
- [2. Antecedentes y estado del arte](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-2-‐-Antecedentes-y-estado-del-arte)
- [3. Requisitos y metodología](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-3-‐-Requisitos-y-metodología)
- [4. Planificación y desarrollo por fases](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-4-‐-Planificación-y-desarrollo-por-fases)
- [5. Arquitectura del sistema](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-5-‐-Arquitectura-del-sistema)
- [6. Entorno de simulación, modelado y control del UAV](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-6-‐-Entorno-de-simulación,-modelado-y-control-del-UAV)
- [7. Mapeado sparse global, asociación, fusión y optimización](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-7-‐-Mapeado-sparse-global,-asociación,-fusión-y-optimización)
- [8. Fiduciales visuales y estimación de pose sin Ground Truth](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-8-‐-Fiduciales-visuales-y-estimación-de-pose-sin-Ground-Truth)
- [9. Asignación de tareas y planificación cooperativa](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-9-‐-Asignación-de-tareas-y-planificación-cooperativa)
- [10. Interfaz 3D de supervisión y operación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-10-‐-Interfaz-3D-de-supervisión-y-operación)
- [11. Reconstrucción densa global multi-dron](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-11-‐-Reconstrucción-densa-global-multi-dron)
- [12. Diseño experimental y validación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-12-‐-Diseño-experimental-y-validación)
- [13. Resultados y discusión](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-13-‐-Resultados-y-discusión)
- [14. Aplicaciones y posibilidades derivadas](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-14-‐-Aplicaciones-y-posibilidades-derivadas)
- [15. Conclusiones y líneas futuras](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-15-‐-Conclusiones-y-líneas-futuras)

## Navegación

Cada capítulo contiene navegación al capítulo anterior, al índice principal y al siguiente, al principio y al final de la página.

## Repositorio

El código, configuraciones y material reproducible del proyecto se mantienen en el repositorio principal **Mapeado-con-Drones**.
