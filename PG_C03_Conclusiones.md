## Conclusiones intervalos de medidas y valores anómalos del grupo 1

Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 


## Conclusiones intervalos de medidas y valores anómalos del grupo 2



## Conclusiones intervalos de medidas y valores anómalos del grupo 3




## Conclusiones intervalos de medidas y valores anómalos del grupo 4




## Conclusión de general convergencia
🔹 ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?
No necesariamente. Aunque los intervalos de Q1 y Q3 pueden mostrar cierta similitud en algunas métricas (como en CBO o DIT, que presentan rangos pequeños), en otras como NM (número de métodos) o TLOC (tamaño del código) hay una gran dispersión entre proyectos, lo que indica diferencias significativas en estructura y complejidad.

Con respecto a la media y la mediana, pueden diferir considerablemente cuando hay valores atípicos. Por ejemplo, si un proyecto tiene una clase o método mucho más grande que los demás, la media se verá más afectada que la mediana. Por tanto, la mediana suele ser más robusta en este tipo de análisis, especialmente cuando hay mucha variabilidad entre proyectos.

🔹 ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?
Sí, es posible una evaluación automatizada basada en métricas estadísticas, especialmente si se establecen umbrales o patrones típicos de calidad. Herramientas de análisis estático pueden recoger estas métricas automáticamente, y comparar los resultados con valores de referencia (como los percentiles) permite identificar proyectos con posibles problemas (clases muy grandes, alta complejidad, acoplamiento excesivo...).

Sin embargo, la evaluación automatizada debe complementarse con juicio humano, ya que métricas similares pueden tener significados distintos según el contexto del proyecto o del dominio.

🔹 ¿Los valores de las métricas pueden depender de los tipos de software?
Totalmente. El tipo de software (web, embebido, empresarial, móvil...) condiciona su arquitectura y, por tanto, sus métricas:

Un software modular y extensible puede tener muchas clases pero con bajo acoplamiento.

En cambio, un programa embebido puede concentrar mucha funcionalidad en pocas clases o métodos.

Los frameworks también afectan: por ejemplo, usar Spring o Django puede implicar muchas anotaciones y estructuras predefinidas.

Por tanto, no es adecuado aplicar los mismos umbrales a todo tipo de proyectos sin contextualizarlos.

🔹 ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?
Sí, el proceso de desarrollo tiene un impacto directo en la calidad del software. Un proceso ágil con revisiones frecuentes, integración continua y pruebas automatizadas suele producir software más robusto y mantenible.

Sería muy interesante incluir métricas de proceso como:

Número de commits por desarrollador (actividad).

Frecuencia de commits (flujo de trabajo).

Número de issues abiertos/cerrados (gestión de tareas).

Cobertura de tests automatizados.

Tiempo medio de resolución de bugs.

Historial de revisiones por archivo/clase (podría correlacionar con complejidad o deuda técnica).

Estas métricas ayudarían a correlacionar la calidad del producto con el comportamiento del equipo de desarrollo.



Analizar los datos en común 