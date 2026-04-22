En este apartado se presentan un conjunto de entidades de código con defectos identificadas. 
Para la identificación de defectos se utilizan herramientas específicas (InCode y PMD), herramientas de medición y valores umbrales (SourceMeter y RefactorIT) e inspecciones de código manual.

Por cada instancia del defecto identificada se debe crear una fila con la siguiente información:
C1: Nombre del defecto.
C2: Tipo de la entidad [subsistema|clase|método].
C3: Nombre único (cualificado) de la entidad anómala. Un mismo defecto puede involucrar varias entidades, una fila por cada una. 
C4: Rango de líneas de código donde aparece e hiperenlace al código fuente de la entidad del repositorio público  
C5: Conjunto de métricas e intervalos utilizados para su identificación si existen.
C6: Otras consultas aplicadas para la detección.

### Paquetes con defectos
|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
                         
### Clases con defectos


*Defectos dentro de clases- Medibles*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Large Class|clase|[org.freeplane.core.ui.components.UITools](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/core/ui/components/UITools.java)|102|WMC=153, ATFD=205, TCC=0.455%|PMD|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |

*Defectos dentro de clases- Complejidad innecesaria*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|ConstructorCallsOverridableMethod|clase|[org.freeplane.core.ui.components.calendar.JDayChooser](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/core/ui/components/calendar/JDayChooser.java)|71–240|ConstructorCallsOverridableMethod|PMD|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



*Defectos dentro de clases -  Duplicación*

|        C1       |        C2        |                                                C3                                               |      C4      |          C5         |                       C6                        |
|-----------------|------------------|-------------------------------------------------------------------------------------------------|--------------|---------------------|-------------------------------------------------|
| Duplicated Code |       Clase      |  [**org.freeplane.core.io.xml.StdXMLBuilder**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/io/xml/StdXMLBuilder.java) y [**org.freeplane.n3.nanoxml.StdXMLBuilder**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/n3/nanoxml/StdXMLBuilder.java) | ~175-220 | LC > 400, VG(Alto)  | Plugin PMD (CPD). Múltiples bloques de más de 100 tokens idénticos entre dos paquetes. |
| Duplicated Code |       Clase      |  [**org.freeplane.core.io.xml.XMLWriter**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/io/xml/XMLWriter.java) y [**org.freeplane.n3.nanoxml.XMLWriter**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/n3/nanoxml/XMLWriter.java) | ~141-170 | LC > 150, VG(Alto)  | Plugin PMD (CPD). Detección de Copy-Paste masivo en la escritura de etiquetas XML. |
| Duplicated Code |   Clase/Método   |  [**org.freeplane.core.ui.components.JAutoCheckBoxMenuItem**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/ui/components/JAutoCheckBoxMenuItem.java) y [**org.freeplane.core.ui.components.JAutoRadioButtonMenuItem**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/ui/components/JAutoRadioButtonMenuItem.java)  | ~41-70 | LC > 25 | Plugin PMD (CPD). Detección de constructores y lógica de UI duplicados en lugar de usar herencia común. |
| Duplicated Code |      Método      |  [**org.freeplane.features.bookmarks.mindmapmode.ui.BookmarkDropTargetListener**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/bookmarks/mindmapmode/ui/BookmarkDropTargetListener.java) y [**org.freeplane.features.bookmarks.mindmapmode.ui.DropExecutor**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/bookmarks/mindmapmode/ui/DropExecutor.java) | ~299-325 | LC > 50, VG(>5)  | Plugin PMD (CPD). Duplicación exacta de la lógica matemática de Drop y posicionamiento del ratón. |
| Duplicated Code |       Clase      |  [**org.freeplane.features.styles.mindmapmode.styleeditorpanel.DetailContentTypeControlGroup**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/styles/mindmapmode/styleeditorpanel/DetailContentTypeControlGroup.java) y [**org.freeplane.features.styles.mindmapmode.styleeditorpanel.NoteContentTypeControlGroup**](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/styles/mindmapmode/styleeditorpanel/NoteContentTypeControlGroup.java)  | ~50-80 | LC > 30 | Plugin PMD (CPD). Copy-Paste de configuración de paneles de opciones sin abstraer el diseño. |



*Defectos dentro de clases -  Lógica condicional*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|CyclomaticComplexity|clase|[org.freeplane.core.util.HtmlUtils](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/core/util/HtmlUtils.java)|49|Complejidad ciclomática total = 131 (> umbral típico 50), máx método = 13|PMD|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


*Defectos entre clases - Datos*

|     C1     |     C2    |                             C3                                |    C4    |           C5           |         C6         |
|------------|-----------|---------------------------------------------------------------|----------|------------------------|--------------------|
| Data Class |   Clase   |  [org.freeplane.features.link.ConnectorExistsCondition](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/features/link/ConnectorExistsCondition.java)  	 |   1-34   | WMC=6, LCOM5=3, NOA=5  | SourceMeter: WMC muy bajo (igual al nº de métodos) y alto número de atributos. |
| Data Class |   Clase   |  [org.freeplane.core.resources.components.QuantityProperty](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/resources/components/QuantityProperty.java)     |   1-84   | WMC=11, LCOM5=1, NOA=4 | SourceMeter: WMC muy bajo (igual al nº de métodos) y alto número de atributos.                   |
| Data Class |   Clase   |  [org.freeplane.features.link.HyperLinkExistsCondition](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/link/HyperLinkExistsCondition.java)         |   1-35   | WMC=6, LCOM5=3, NOA=4  | SourceMeter: WMC muy bajo (igual al nº de métodos) y alto número de atributos. |
| Data Class |   Clase   |  [org.freeplane.core.resources.components.NumberSliderProperty](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/resources/components/NumberSliderProperty.java) |   1-51   | WMC=8, LCOM5=1, NOA=4  | SourceMeter: WMC muy bajo (igual al nº de métodos) y alto número de atributos. |
| Data Class |   Clase   |  [org.freeplane.core.resources.components.StringProperty](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/core/resources/components/StringProperty.java)       |   1-37   | WMC=6, LCOM5=1, NOA=4  | SourceMeter: WMC muy bajo (igual al nº de métodos) y alto número de atributos. |


*Defectos entre clases – Herencia*

|     C1     |     C2    |                             C3                              |    C4   |           C5          |                       C6                        |
|------------|-----------|-------------------------------------------------------------|---------|-----------------------|-------------------------------------------------|
| Lazy Class |   Clase   |  [org.freeplane.features.map.FirstGroupNodeFlag](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/map/FirstGroupNodeFlag.java)  	       |   1-4   | NLOC=4, WMC=1, NOA=1  | SourceMeter: NLOC inferior a 10 y WMC muy bajo. |
| Lazy Class |   Clase   |  [org.freeplane.features.map.SummaryNodeFlag](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/map/SummaryNodeFlag.java)                 |   1-4   | NLOC=4, WMC=1, NOA=1  | SourceMeter: NLOC inferior a 10 y WMC muy bajo. |
| Lazy Class |   Clase   |  [org.freeplane.view.swing.map.DrawableNothing](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/view/swing/map/DrawableNothing.java)               |   1-4   | NLOC=4, WMC=1, NOA=1  | SourceMeter: NLOC inferior a 10 y WMC muy bajo. |
| Lazy Class |   Clase   |  [org.freeplane.features.link.ConnectorArrowsRenderedContent](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/link/ConnectorArrowsRenderedContent.java) |   1-6   | NLOC=6, WMC=1, NOA=1  | SourceMeter: NLOC inferior a 10 y WMC muy bajo. |
| Lazy Class |   Clase   |  [org.freeplane.features.link.ConnectorShapeRenderedContent](https://www.google.com/search?q=https://github.com/freeplane/freeplane/blob/master/freeplane/src/main/java/org/freeplane/features/link/ConnectorShapeRenderedContent.java)  |   1-6   | NLOC=6, WMC=1, NOA=1  | SourceMeter: NLOC inferior a 10 y WMC muy bajo. |


*Defectos entre clases – Responsabilidad*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|TooManyMethods|clase|[org.freeplane.core.util.HtmlUtils](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/core/util/HtmlUtils.java)|49|Número de métodos > umbral (clase con demasiadas responsabilidades)|PMD|
|TooManyMethods|clase|[org.freeplane.core.resources.ResourceController](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/core/resources/ResourceController.java)|60|Número de métodos > umbral (clase “God Class”)|PMD|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


*Defectos entre clases- Adecuación al cambio*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|Divergent Change|clase|[org.freeplane.view.swing.map.MapView](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/view/swing/map/MapView.java)|          |LOC=2606 , NM=238 , RFC=398 → clase muy grande con múltiples responsabilidades de visualización, interacción y gestión del mapa|SourceMeter + revisión manual|
|Divergent Change|clase|[org.freeplane.view.swing.map.NodeView](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane/src/main/java/org/freeplane/view/swing/map/NodeView.java)|          |LOC=2215 , NM=170 , RFC=360 →  mezcla de responsabilidades de renderizado, estado y comportamiento de nodos|SourceMeter + revisión manual|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |


*Defectos entre clases- Biblioteca de clases*

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |



### Métodos con defectos

|     C1     |     C2    |     C3      |    C4    |          C5             |     C6             |
|------------|-----------|-------------|----------|-------------------------|--------------------|
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
|            |           |             |          |                         |                    |
