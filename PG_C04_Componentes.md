# PG_C04 – Componentes del sistema

## 1. Descripción arquitectónica general

Para el análisis de calidad de esta práctica, se ha evaluado el código fuente de Freeplane, una aplicación de escritorio desarrollada en Java orientada a la gestión del conocimiento mediante mapas mentales.

A nivel macro-arquitectónico, Freeplane presenta un diseño híbrido: un núcleo monolítico fuertemente acoplado basado en el patrón Modelo-Vista-Controlador, rodeado por un subsistema de extensibilidad que intenta descentralizar las nuevas funcionalidades. Esta evolución histórica ha generado una arquitectura funcionalmente muy rica, pero con notables focos de deuda técnica en sus componentes centrales.

---

## 2. Identificación de Subsistemas y Componentes Críticos

El análisis estático ha revelado que la complejidad de la aplicación recae en los siguientes componentes fundamentales:

#### 2.1 El Núcleo del Modelo de Datos (Dominio)

org.freeplane.features.map define la estructura de datos jerárquica (árboles n-arios) que compone el mapa mental. Gestiona el estado de los datos puros sin importar su representación visual. Es el subsistema más crítico. Su entidad principal, NodeModel, actúa como el contenedor universal de las propiedades de un nodo. Con el paso de los años, ha absorbido tantas responsabilidades que se ha convertido en una clara Large Class (God Class), dificultando la mantenibilidad del modelo de negocio.

#### 2.2 El Motor de Renderizado (Vista Swing)

org.freeplane.view.swing.map traduce el árbol lógico del modelo a componentes visuales interactivos en la pantalla del usuario, gestionando coordenadas, zooms, y eventos de ratón. Debido a las limitaciones de la librería gráfica de Java (Swing), este componente sufre de un alto nivel de acoplamiento. Entidades como MapView concentran miles de líneas de código mezclando lógica de dibujado con gestión de eventos, siendo el ejemplo perfecto del defecto Divergent Change y constituyendo un Large Package.

#### 2.3 Sistema de Gestión de Modos (Controlador Central)

org.freeplane.features.mode Freeplane funciona por "Modos" (Modo Mapa, Modo Archivo). Este controlador intercepta las acciones del usuario y dicta cómo debe reaccionar el Modelo y actualizarse la Vista en función del modo actual. Las clases de control (como Controller) actúan como orquestadores absolutos. Esta centralización excesiva provoca que estas clases presenten métricas altísimas de Complejidad Ciclomática y el defecto de tener Demasiados Métodos (Too Many Methods).

##### 2.4 Infraestructura de Soporte y Parches (Utilidades)

org.freeplane.core.util provee herramientas transversales que no pertenecen al dominio de los mapas mentales (acceso a disco, renderizado HTML, matemáticas). Permite evidenciar el paso del tiempo en el proyecto. Clases como HtmlUtils o FileUtils contienen decenas de métodos estáticos inconexos. Representan el defecto Incomplete Library Class, ya que nacieron para parchear funciones que las versiones antiguas de Java no traen de serie.

#### 2.5. Subsistema de Extensibilidad (Plugins)

freeplane_plugin_script, freeplane_plugin_latex aislan características avanzadas (como la ejecución de scripts en Groovy o el renderizado de fórmulas matemáticas) fuera del núcleo monolítico. Representa la parte "sana" de la arquitectura. Al usar módulos separados, mitiga en parte el riesgo de que el núcleo siga creciendo descontroladamente.

---

## 3. Evaluación de Mantenibilidad (ISO 9126)

Con base en los componentes analizados, la facilidad de mantenimiento del sistema presenta claros contrastes:

    · Analizabilidad: Compleja en el núcleo. La alta concentración de responsabilidades en el controlador y el motor de dibujado hace que entender el flujo de ejecución requiera un alto esfuerzo cognitivo.

    · Cambiabilidad: Comprometida por el alto acoplamiento estructural. La modificación de una característica base del mapa mental suele requerir cascadas de cambios (Divergent Change) a través de NodeModel y NodeView.

    · Estabilidad: Pese a sus defectos de código estructurales (Code Smells), la aplicación goza de alta estabilidad en ejecución, respaldada por su madurez funcional y la encapsulación lograda en su capa de plugins periféricos.