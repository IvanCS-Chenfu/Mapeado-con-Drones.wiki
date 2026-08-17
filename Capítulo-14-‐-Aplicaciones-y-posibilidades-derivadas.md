# Capítulo 14 ‐ Aplicaciones y posibilidades derivadas

[← Capítulo 13: Resultados y discusión](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-13-‐-Resultados-y-discusión) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 15: Conclusiones y líneas futuras →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-15-‐-Conclusiones-y-líneas-futuras)

---

## 14.1 El mapa sparse como producto reutilizable

Uno de los aspectos más relevantes del proyecto es que el mapa sparse puede ser tan importante como la reconstrucción densa, e incluso más útil en aplicaciones donde el objetivo principal sea localizarse y navegar. Los KeyFrames, MapPoints, descriptores y relaciones visuales constituyen una memoria del entorno que puede reutilizarse sin necesidad de reconstruir una superficie detallada en cada misión. Esto permite separar la fase de cartografiado de la fase de utilización del mapa. Un agente puede construir el mapa y otro diferente cargarlo posteriormente para intentar relocalizarse. El valor del mapa no se limita, por tanto, a la visualización de puntos: su estructura visual puede convertirse en una infraestructura común para distintos robots.

## 14.2 Cartografiado mediante dispositivos portátiles

Como posibilidad conceptual, un dispositivo portátil con dos cámaras podría recorrer una zona mientras una persona camina y enviar la información visual a un servidor. Un ejemplo de formato sería unas gafas inteligentes estéreo o un dispositivo equivalente. El servidor podría construir únicamente el mapa sparse, con la reconstrucción dense deshabilitada para reducir transporte y procesamiento. Esta aplicación no forma parte de la implementación del TFG. Se utiliza para ilustrar que la arquitectura no depende necesariamente de que el sensor esté montado en un dron. Si las interfaces de adquisición, identidad y calibración se mantienen, distintas plataformas podrían alimentar el mismo backend de mapa.

## 14.3 Navegación de robots sobre mapas preexistentes

Un mapa sparse exportado podría entregarse a otro UAV o robot terrestre para que disponga de conocimiento visual previo del entorno. Combinado con un buen control y planificación, este tipo de mapa puede ayudar a relocalizarse y desplazarse entre zonas ya cartografiadas sin repetir desde cero toda la adquisición. La aplicación urbana de esta idea es especialmente interesante: mapas visuales de calles o espacios podrían reutilizarse por diferentes robots que necesiten ir de un punto a otro.

Sin embargo, demostrar navegación urbana real, mantenimiento de mapas a gran escala y actualización por cambios temporales queda fuera del alcance del TFG.

## 14.4 Reconstrucción geométrica y fabricación

Cuando la nube densa está habilitada, el resultado puede utilizarse para inspección, visualización o generación de modelos geométricos. Una cadena de postprocesado puede transformar la nube en una malla y, si la superficie es cerrada y suficientemente limpia, preparar un modelo para impresión 3D. La generación de G-code requiere además una etapa de slicing específica de la impresora/material. Este flujo constituye un objetivo complementario de integración para la Fase 9, no una propiedad automática de cualquier nube generada. La calidad de mallado dependerá directamente de huecos, ruido, dobles superficies y resolución del mapa denso.

## 14.5 Mapeado masivo con agentes económicos

La motivación de bajo coste apunta a una visión de largo plazo: utilizar un gran número de robots o drones relativamente sencillos para repartir el trabajo de cartografiado. En un escenario idealizado, múltiples UAV podrían desplegarse sobre una zona extensa, observar regiones en paralelo y enviar sus mapas al mismo servidor o a una infraestructura escalada. Trasladar esta idea al centro de una ciudad implicaría problemas adicionales que el TFG no intenta resolver: normativa y autorizaciones, seguridad sobre personas, comunicaciones, cobertura de red, autonomía energética, tolerancia a fallos, privacidad, meteorología, oclusiones, objetos dinámicos y mantenimiento del mapa. Por tanto, se presenta como una dirección tecnológica, no como una afirmación de viabilidad inmediata.

## 14.6 Arquitectura multi-plataforma

A largo plazo, el mismo mapa podría ser alimentado y consumido por drones, robots terrestres y dispositivos portátiles. La separación entre front-end local, servidor global y productos exportables favorece esta posibilidad. Para convertirla en una plataforma real sería necesario estandarizar interfaces de calibración, descriptores, versiones del vocabulario, persistencia y relocalización entre hardware heterogéneo.

> [!WARNING]
> Pendiente de completar o confirmar: Cuando se implemente la exportación sparse de Fase 9, añadir aquí un ejemplo real de fichero generado, tamaño, contenido y procedimiento de carga. Si se prueba relocalización con una segunda ejecución, usar ese experimento como evidencia de la utilidad derivada del mapa sparse.

---

[← Capítulo 13: Resultados y discusión](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-13-‐-Resultados-y-discusión) · [🏠 Índice principal](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki) · [Capítulo 15: Conclusiones y líneas futuras →](https://github.com/IvanCS-Chenfu/Mapeado-con-Drones/wiki/Capítulo-15-‐-Conclusiones-y-líneas-futuras)
