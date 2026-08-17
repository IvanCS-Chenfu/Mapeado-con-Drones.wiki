# Capítulo 10 ‐ Interfaz 3D de supervisión y operación

[← Capítulo 9: Asignación de tareas y planificación cooperativa](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-9-‐-Asignación-de-tareas-y-planificación-cooperativa) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 11: Reconstrucción densa global multi-dron →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-11-‐-Reconstrucción-densa-global-multi-dron)

---

## 10.1 Objetivo de la Fase 7

La GUI operacional será una aplicación de escritorio propia implementada con C++, Qt, OpenGL y ROS 2. No embebe RViz2 ni sustituye al visualizador JavaScript de la Fase 3: esas herramientas sirven para diagnóstico técnico del backend, mientras que la GUI está orientada a operación y supervisión del sistema completo. El proceso GUI es independiente del servidor de mapa. Cerrar la ventana no debe detener tracking, mapeado, control ni coordinación.

## 10.2 Arquitectura de datos

Los callbacks ROS 2 actualizan caches de un GuiDataModel. El thread de Qt/OpenGL consume snapshots coherentes y nunca modifica widgets desde threads ROS. Los buffers gráficos pesados se reconstruyen solo cuando cambia la revisión de los datos, evitando copiar toda la nube en cada frame.

```text
ROS 2 subscriptions/clients → caches del modelo → snapshots → thread
Qt/OpenGL → capas de renderizado
```

*Figura 10.1: Frontera conceptual entre ROS 2 y el renderizado de la GUI. Fuente: Elaboración propia.*

## 10.3 Layout

La ventana se organiza en una toolbar superior, un gran viewport 3D, una columna lateral con tarjetas de drones, un bloque de creación de tareas y un inspector de la entidad seleccionada. El viewport utiliza el frame world y proporciona grid, cámara perspectiva, orbit, pan y zoom.

> [!NOTE]
> Figura/diagrama pendiente: Añadir mockup/diagrama de la ventana y, cuando se implemente, captura del layout definitivo con varios drones.

## 10.4 Capas de renderizado

La infraestructura de RenderLayer permite activar o desactivar capas independientes:

- nube sparse global;
- KeyFrames;
- poses estimadas de drones;
- fiduciales;
- trayectoria futura actualmente reservada de cada dron;
- nube densa global cuando la Fase 8 la produzca.

La capa sparse dispone de un umbral de score exclusivamente visual y de un gradiente rojo–amarillo–verde. El filtro no modifica score ni elimina puntos del backend.

## 10.5 Picking e inspector

El picking 3D permite seleccionar entidades del viewport. Como requisito mínimo, un MapPoint debe mostrar su posición en world; la infraestructura se extiende a KFs, drones, fiduciales y otros objetos. Seleccionar un punto no crea automáticamente una tarea.

## 10.6 Tarjetas de drones

El panel lateral crea una tarjeta por UAV con ID/nombre, estado de localización, tarea actual, progreso disponible y metadatos útiles. Cuando el número de drones supera el espacio vertical se utiliza scroll. La GUI no inventa un porcentaje de progreso: si la tarea puede calcularlo, el productor lo publica.

## 10.7 Creación de tareas desde la GUI

La interfaz prepara tres operaciones principales:

GO_TO enviar una pose absoluta (x, y, z, yaw) a un dron mediante el TaskManager/planner de la Fase 6;

CAPTURE_SPARSE desplazarse a una pose y esperar a que ORB-SLAM3 cree naturalmente un KeyFrame, sin forzarlo desde la GUI;

CAPTURE_DENSE contrato de interfaz para solicitar una captura densa; su implementación real pertenece a la Fase 8.

## 10.8 Preparación para datos densos

La capa DenseMapLayer debe diseñarse antes de tener una reconstrucción real grande para evitar rehacer la GUI. La Fase 7 puede validarla con datos sintéticos o replay, dejando a la

Fase 8 la integración funcional.

## 10.9 La GUI como validación cruzada

La interfaz sirve además para corroborar visualmente salidas de fases anteriores. Un error en el mensaje recibido no se corrige gráficamente: se vuelve a la fase propietaria. Por ejemplo, una pose incorrecta corresponde a Fase 5; una nube sparse incoherente, a Fase 3; una trayectoria errónea, a Fase 6.

> [!IMPORTANT]
> Validación y resultados pendientes: Medir FPS/render, uso de CPU/GPU/memoria y coste de actualización con nubes representativas. Probar cierre/reapertura de la GUI, múltiples drones, filtros de score, picking y creación de tareas sin afectar al backend.

---

[← Capítulo 9: Asignación de tareas y planificación cooperativa](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-9-‐-Asignación-de-tareas-y-planificación-cooperativa) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 11: Reconstrucción densa global multi-dron →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-11-‐-Reconstrucción-densa-global-multi-dron)
