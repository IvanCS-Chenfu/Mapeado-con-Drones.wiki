# Capítulo 11 ‐ Reconstrucción densa global multi-dron

[← Capítulo 10: Interfaz 3D de supervisión y operación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-10-‐-Interfaz-3D-de-supervisión-y-operación) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 12: Diseño experimental y validación →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-12-‐-Diseño-experimental-y-validación)

---

## 11.1 Objetivo y relación con el mapa sparse

La Fase 8 crea una reconstrucción densa global a partir de estéreo, pero no fusiona conceptualmente la nube densa y el mapa sparse en una única representación. El sparse mantiene localización, estructura visual y descriptores; el dense aporta geometría detallada. Ambos se relacionan mediante las poses globales de los KeyFrames. El pipeline denso se ejecuta en servidor para mantener ligero al UAV. El dron transporta información de cámara; el servidor calcula disparidad, profundidad, subnubes, fusión y productos volumétricos.

## 11.2 Activación opcional

La arquitectura se preparará para que la generación dense pueda habilitarse o deshabilitarse mediante configuración. En modo sparse-only, todo el pipeline de localización, asociación, navegación y exportación del mapa visual debe seguir siendo funcional. Esta propiedad permite reutilizar el sistema en aplicaciones donde interesa un mapa para relocalización pero no una reconstrucción geométrica completa.

> [!WARNING]
> Pendiente de completar o confirmar: Definir el nombre y ownership del parámetro que activa la reconstrucción densa y comprobar que deshabilitarla elimina el coste de transporte/proceso correspondiente sin modificar resultados sparse.

## 11.3 Calibración y asociación exacta con KeyFrames

Antes de generar puntos 3D deben cerrarse intrínsecos, baseline, rectificación, extrínsecos y frames. Cuando ORB-SLAM3 crea un KF, el wrapper podrá emitir temporalmente el par izquierda/derecha exacto utilizado por TrackStereo(), identificado por

$$\text{DenseKF}=(\texttt{drone\_id},\ \texttt{map\_epoch},\ \texttt{kf\_id}).$$

Las imágenes no se almacenan permanentemente como parte del mapa; sirven para producir la subnube y pueden descartarse después.

## 11.4 Disparidad, profundidad y DenseSubcloud

En el servidor, OpenCV procesa el par estéreo y genera disparity/depth. A partir de calibración y color se construye una DenseSubcloud expresada en el frame de la cámara/KF de origen. Esta elección evita congelar inmediatamente los puntos en world. Open3D podrá utilizarse para estructuras, filtrado, visualización o algoritmos de registro que finalmente se seleccionen, pero la responsabilidad exacta de cada librería se documentará cuando se cierre la implementación.

> [!WARNING]
> Pendiente de completar o confirmar: Comparar los algoritmos estéreo de OpenCV que resulten compatibles con el proyecto. Documentar rectificación, parámetros, rango útil de profundidad, zonas inválidas, filtros y confianza.

## 11.5 Base canónica y colocación en world

DenseKeyFrameDatabase mantiene una subnube local por DenseKF aceptado. La posición global se obtiene siempre a partir de la pose vigente del KF:

$$
{}^{W}\mathbf{p} = {}^{W}T_{KF}\,{}^{KF}\mathbf{p}.
$$

Si una optimización sparse mueve el KF, la subnube visual debe seguirlo. Los productos fusionados que ya acumularon su contribución requieren una retirada/reintegración explícita.

## 11.6 Selección de DenseKeyFrames

Generar una nube para cada KF puede introducir gran redundancia. Se aplicará una política de selección que compare la nueva vista con DenseKF recientes y evite almacenar observaciones prácticamente equivalentes, sin eliminar ni modificar los KFs sparse de ORB-SLAM3.

## 11.7 Calidad de profundidad y subnubes

La calidad depende de textura, movimiento, oclusiones, bordes y calibración. Cada subnube podrá clasificarse mediante métricas/confianza para distinguir observaciones buenas, provisionales o rechazables. Las zonas poco texturizadas son especialmente relevantes para cámaras económicas.

> [!IMPORTANT]
> Validación y resultados pendientes: Presentar ejemplos de disparity/depth bueno y malo, histogramas o métricas de confianza, efectos de filtros y casos de superficies problemáticas. Evitar elegir parámetros solo por apariencia visual.

## 11.8 Dos escalas de representación global

El diseño contempla dos productos derivados complementarios:

1. occupancy gruesa: voxels del ROI con estados UNKNOWN/FREE/OCCUPIED y evidencia/confianza, útil para cobertura y planificación;
2. geometría fina: estructura sparse por blocks/voxels observados, preparada para fusión geométrica y posible evolución hacia una representación TSDF-like si los experimentos la justifican.

Un rayo de profundidad que no produzca una subnube persistente todavía puede aportar evidencia de espacio libre/ocupado a la occupancy.

## 11.9 Reintegración tras optimizaciones

Cuando cambia una pose global no basta con dibujar la subnube en otro lugar: los voxels o superficies ya fusionados contienen su contribución anterior. La reintegración incremental identifica bloques afectados, retira o invalida la contribución vieja y vuelve a integrarla con la pose nueva. Esta operación debe ser local para no reconstruir todo el mapa ante cada corrección.

## 11.10 Registro dense-dense y realimentación al sparse

Las subnubes de distintos KFs pueden solaparse. Un registro fiable produce una medida relativa entre KFs con residual/calidad. Inicialmente esta medida mejora el producto dense; en una etapa posterior, únicamente las relaciones suficientemente fiables se convierten en constraints del grafo sparse y reutilizan el optimizador de Fase 3. La realimentación es bidireccional pero controlada: el sparse posiciona dense y dense puede aportar restricciones adicionales. Ninguna de estas operaciones modifica datos raw.

## 11.11 Refinamiento de MapPoints

Una superficie densa fiable puede sugerir una posición publicada más coherente para un MapPoint ruidoso. Estas correcciones se almacenarán como derivados, nunca reescribiendo RawMapDatabase. El builder sparse consulta la corrección al construir la salida.

## 11.12 Cobertura y necesidades de densificación

La occupancy y la geometría fina permiten localizar huecos, baja densidad, baja confianza, dobles superficies o incoherencias. El backend dense produce una necesidad geométrica estructurada; el gestor de tareas de Fase 6 decide qué dron la atiende.

## 11.13 Capturas densas estacionarias

Cuando se requiere reparar o densificar una zona, un dron puede llegar a una pose, detenerse y permitir que el servidor combine varios pares estéreo de los topics normales.

Estas DenseHQCapture no necesitan forzar la creación de un KeyFrame. Pueden sustituir una subnube mala asociada a un DenseKF o registrarse contra una zona sin KF adecuado.

## 11.14 Uso en planificación

Tras integrar la Fase 8, el planner puede combinar occupancy, geometría dense y mapa sparse. Aun así, la comprobación local de depth permanece activa: el mapa global puede estar desactualizado o no contener un obstáculo recién observado.

## 11.15 Rendimiento, transporte y compresión

La fase medirá coste en dron, red y servidor, tamaño de colas, memoria y latencia. La compresión de imágenes no se introduce por anticipado; se decidirá si las mediciones muestran que el transporte se convierte en cuello de botella. El dense nunca debe bloquear el control ni la ingesta sparse.

## 11.16 Persistencia y exportación

El producto denso final debe poder descargarse junto con metadatos de calibración, parámetros y revisión del mapa sparse que lo generó. La exportación no incluirá de forma permanente todas las imágenes originales salvo necesidad justificada. Una extensión posterior podrá convertir la nube a malla. Si se pretende fabricar el resultado mediante impresión 3D, el flujo correcto incluirá una etapa de mallado/reparación y una herramienta de slicing que genere G-code para la máquina seleccionada; no se presupone que una nube de puntos cruda sea directamente imprimible.

> [!IMPORTANT]
> Validación y resultados pendientes: Definir formatos de exportación, prueba de carga independiente, tamaño de los ficheros y conservación de unidades/frames. Si se implementa malla/G-code en Fase 9, documentar herramienta, parámetros, reparación de superficie y resultado físico o simulación de slicing.

---

[← Capítulo 10: Interfaz 3D de supervisión y operación](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-10-‐-Interfaz-3D-de-supervisión-y-operación) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 12: Diseño experimental y validación →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-12-‐-Diseño-experimental-y-validación)
