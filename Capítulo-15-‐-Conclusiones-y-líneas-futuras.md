# Capítulo 15 ‐ Conclusiones y líneas futuras

[← Capítulo 14: Aplicaciones y posibilidades derivadas](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-14-‐-Aplicaciones-y-posibilidades-derivadas) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Índice principal →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki)

---

## 15.1 Conclusiones

> [!WARNING]
> Pendiente de completar o confirmar: Redactar las conclusiones después de completar la evaluación. Deben responder explícitamente a los objetivos del Capítulo 1, indicar resultados cuantitativos principales y separar logros demostrados de ideas conceptuales o extensiones.

## 15.2 Aportaciones del trabajo

La versión final deberá sintetizar, al menos, las aportaciones que hayan quedado realmente implementadas: plataforma de control del UAV, arquitectura centralizada de bajo coste, mapa sparse global, separación raw/derivado, asociación y fusión multi-dron, optimización común, fiduciales visuales, pose sin GT, misión y coordinación, GUI, reconstrucción densa, exportaciones y herramientas de reproducibilidad.

> [!WARNING]
> Pendiente de completar o confirmar: Actualizar esta sección después de cerrar Fase 9 y eliminar cualquier aportación que no haya llegado a implementarse o validarse.

## 15.3 Limitaciones

Existen limitaciones inherentes al alcance: la validación principal se realiza en simulación; la red no se modela con todo el detalle de un despliegue inalámbrico; no se dispone inicialmente de ground truth denso; la centralización puede convertirse en cuello de botella; y la percepción exclusivamente visual puede degradarse por iluminación, poca textura, movimiento o superficies difíciles. La ausencia de IMU y GPS es simultáneamente una restricción y una decisión consciente. No debe describirse únicamente como una carencia: forma parte de la hipótesis de agentes económicos. La discusión final deberá determinar hasta qué punto esta decisión es viable con las cámaras y escenarios evaluados.

## 15.4 Fase 9: integración y hardening

La última fase se definirá después de observar el sistema completo. Sus objetivos candidatos incluyen:

- eliminar deuda técnica y rutas legacy que ya no sean necesarias;
- cerrar persistencia y exportación del mapa sparse y dense;
- implementar o evaluar conversión a malla y flujo hacia slicing/G-code;
- ampliar pruebas de carga, memoria, colas y recuperación;
- revisar parámetros globales con los datos experimentales finales;
- añadir mundos o condiciones que expongan fallos no visibles en el escenario base.

## 15.5 Líneas futuras y extensiones

Las siguientes líneas se consideran especialmente relevantes, pero no se presentan como resultados del TFG:

- personas y objetos dinámicos: detectar regiones móviles, evitar utilizarlas como landmarks persistentes y planificar para no colisionar con ellas;
- espejos, cristales y reflejos: identificar o mitigar geometría visual incompatible con una escena rígida convencional;
- condiciones de iluminación difíciles: exterior/interior, contraluces, noche o cambios bruscos;
- hardware físico económico: validar cámaras y plataforma real con el menor conjunto de sensores posible;
- comunicación real: medir Wi-Fi, pérdidas, retardo, compresión y desconexiones;
- mapas urbanos persistentes: actualización de mapas cuando la ciudad cambia y compartición entre plataformas;
- semántica: clasificar superficies/objetos para enriquecer planificación y reconstrucción;
- arquitecturas distribuidas: reducir el cuello de botella central cuando el número de agentes sea muy grande;
- mejora de fabricación: reparación automática de mallas y criterios para decidir si una reconstrucción es imprimible.

## 15.6 Visión de largo plazo

El proyecto explora una idea más amplia que la reconstrucción de una vivienda en Gazebo: convertir información visual capturada por múltiples agentes baratos en una representación compartida que pueda ser reutilizada para mapeado, relocalización y navegación. La posibilidad de crear mapas con drones, robots o dispositivos portátiles y después reutilizarlos por otros agentes constituye una dirección natural si la arquitectura demuestra suficiente robustez.

> [!WARNING]
> Pendiente de completar o confirmar: Cerrar este capítulo con una valoración crítica basada en resultados: qué parte de esta visión queda respaldada por el TFG, qué parte permanece especulativa y cuáles son los siguientes experimentos razonables.

---

[← Capítulo 14: Aplicaciones y posibilidades derivadas](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-14-‐-Aplicaciones-y-posibilidades-derivadas) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Índice principal →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki)
