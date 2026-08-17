# Capítulo 2 ‐ Antecedentes y estado del arte

[← Capítulo 1: Introducción](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-1-‐-Introducción) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 3: Requisitos y metodología →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-3-‐-Requisitos-y-metodología)

---

## 2.1 SLAM visual basado en características

El SLAM visual estima simultáneamente la trayectoria de una cámara y una representación del entorno a partir de secuencias de imágenes. Los sistemas basados en características detectan elementos repetibles, calculan descriptores y mantienen relaciones geométricas entre observaciones. ORB-SLAM2 consolidó una arquitectura abierta para cámaras monoculares, estéreo y RGB-D [1]; posteriormente, ORB-SLAM3 amplió la familia y constituye la base seleccionada para este trabajo [2]. La modalidad estéreo resulta especialmente relevante para este TFG porque proporciona información métrica a partir de dos cámaras y evita depender de un sensor de profundidad específico. La elección también es coherente con la restricción de mantener el dron funcionalmente limitado a percepción visual.

## 2.2 SLAM cooperativo y multi-robot

Un sistema multi-robot debe resolver problemas que no aparecen de la misma forma en un único agente: identidad de mapas, transformación entre marcos, asociación de observaciones, comunicación, coherencia global y reparto del coste computacional. La literatura incluye arquitecturas centralizadas, distribuidas e híbridas y diferentes supuestos sobre GPS, IMU o conocimiento previo de las transformaciones. Los trabajos de SLAM cooperativo en entornos sin GPS muestran la relevancia de relacionar las observaciones de varios UAV [3]. El enfoque de este TFG es centralizado: cada dron mantiene el front-end y el control local, mientras que el servidor posee la autoridad del mapa global. La revisión bibliográfica definitiva deberá comparar esta decisión con alternativas distribuidas y analizar su impacto sobre escalabilidad, tolerancia a fallos y comunicaciones.

## 2.3 Reconocimiento de lugares y relación entre submapas

El reconocimiento de lugares permite proponer que dos observaciones separadas corresponden a una misma zona. En el proyecto, BoW se utiliza únicamente como generador de candidatos. Una coincidencia visual no se considera por sí sola un cierre válido: debe superar validación geométrica sobre regiones y subnubes, matching de descriptores y RANSAC. Esta separación es importante para reducir falsos positivos en entornos repetitivos. La arquitectura combina además información absoluta procedente de fiduciales y relaciones relativas procedentes de solapes visuales. Ambas fuentes se integran en el grafo global, pero no tienen la misma semántica: un fiducial conocido fija una observación respecto al marco world, mientras que un loop relaciona dos regiones del mapa.

## 2.4 Fiduciales visuales

Las marcas fiduciales proporcionan referencias geométricas identificables y, si su pose global es conocida, permiten transformar una observación local en una restricción absoluta. El diseño de la Fase 4 utiliza una familia AprilTag 36h11 y cubos multicara, con detección en la imagen izquierda exacta asociada a un KeyFrame. La revisión final deberá justificar esta elección y comparar robustez, precisión, coste de detección y limitaciones de observación planar.

## 2.5 Optimización de grafos de poses

La integración de submapas exige ajustar poses relacionadas por restricciones potencialmente ruidosas. El proyecto utiliza un grafo sobre SE(3) y un optimizador desarrollado específicamente para el backend. La formulación definitiva deberá contextualizarse respecto a técnicas de pose graph optimization, definir los tipos de restricciones, residuos, ponderaciones, robustificación, criterio de convergencia y procedimiento de validación.

## 2.6 Reconstrucción densa estéreo y fusión volumétrica

La reconstrucción densa a partir de estéreo requiere calibración, rectificación, cálculo de disparidad, conversión a profundidad, reproyección tridimensional y fusión de múltiples vistas. El diseño del TFG separa la nube densa de la representación sparse: cada subnube densa permanece ligada a su KeyFrame y el servidor mantiene productos derivados para geometría fina y occupancy. Esta decisión permite reintegrar información cuando cambia la pose de un KF. La revisión definitiva deberá comparar algoritmos de disparidad disponibles en OpenCV, filtrado de profundidad, registro entre nubes, voxelización y representaciones tipo TSDF, así como herramientas de Open3D que resulten finalmente utilizadas.

## 2.7 Planificación activa y coordinación multi-dron

El proyecto separa asignación global de tareas, planificación local y coordinación Dron-Dron. La percepción estéreo local se utiliza como autoridad de seguridad frente a obstáculos, mientras que el mapa sparse y el estado de tracking ayudan a seleccionar vistas que mantengan la localización. El servidor no planifica paredes para cada dron, sino que arbitra reservas espaciales y puede proponer desvíos frente a conflictos con otros UAV.

## 2.8 Mapas visuales reutilizables

Una motivación adicional es la reutilización del mapa sparse como infraestructura de localización. Una representación formada por KeyFrames, landmarks, descriptores y relaciones puede ser útil aunque no se genere una nube densa. Esta propiedad abre aplicaciones donde el dispositivo que crea el mapa no tiene por qué ser el mismo agente que lo recorre posteriormente.

> [!WARNING]
> Pendiente de completar o confirmar: Ampliar este capítulo con una búsqueda bibliográfica sistemática y una tabla comparativa. Para cada familia de trabajos, documentar sensores, arquitectura, número de robots, tipo de mapa, asociación/fusión, optimización, entorno de validación y disponibilidad de código. Añadir referencias únicamente después de verificarlas en su fuente original.

---

[← Capítulo 1: Introducción](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-1-‐-Introducción) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 3: Requisitos y metodología →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-3-‐-Requisitos-y-metodología)
