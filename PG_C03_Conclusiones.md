#  Conclusiones intervalos de medidas y valores anómalos

Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 

##  Métricas de paquetes
Estas métricas analizan los atributos de los paquetes a nivel general.

NA (Número de atributos): Ambos proyectos (Dropwizard y Quarkus) presentan un intervalo de 0-0 en su rango intercuartílico (Q1-Q3). Esto indica que no se han detectado atributos a nivel de paquete, lo cual es coherente con las buenas prácticas de Java (donde el estado se encapsula en las clases y no existen variables globales sueltas en los paquetes).

NCL (Número de clases): Hay una gran convergencia entre ambos frameworks. Dropwizard presenta un intervalo que va desde 2 hasta 12 clases, mientras que Quarkus oscila de 1 a 11 clases por paquete en el 75% de su código. Esto sugiere una excelente y estandarizada modularización en ambos proyectos, donde evitan crear paquetes superpoblados, manteniendo un límite sano en torno a las 11 o 12 clases.

NM (Número de métodos): Presentan intervalos amplios pero sorprendentemente idénticos. Dropwizard va de 3 a 53 métodos por paquete, y Quarkus de 2 a 54 métodos. Esta amplitud indica que en ambos sistemas conviven paquetes muy ligeros con paquetes centrales que agrupan mucha más funcionalidad y lógica de negocio.

TLOC (Tamaño del paquete): Aquí es donde vemos la diferencia de densidad. El 75% de los paquetes de Dropwizard oscila entre 80 y 1.333 líneas de código, mientras que los de Quarkus van desde 74 hasta 1.929 líneas. Aunque tienen el mismo número de métodos y clases por paquete, el techo (Q3) de Quarkus es notablemente más alto. Esto refleja que el código interno de las clases de Quarkus es más denso y extenso que el de Dropwizard.

##  Métricas de clases (Chidamber y Kemerer)
Estas métricas ayudan a evaluar el diseño orientado a objetos.

WMC (Complejidad): Intervalos bajos en general en ambos proyectos. Dropwizard presenta un rango intercuartílico de 1 a 6, mientras que Quarkus muestra una ligera mayor variedad y complejidad general en sus clases, alcanzando un rango de 1 a 8.

RFC, CBO: Valores bajos en todos los casos, indicando bajo acoplamiento y menor complejidad en la interacción entre clases. Dropwizard tiene un CBO de 1-4 y un RFC de 2-8. Quarkus es incluso más independiente, con un CBO de 1-3 y un RFC de 1-7, demostrando un diseño de microservicios muy desacoplado.

LCOM5 (Falta de cohesión): Muy bajo en ambos casos (0-2). Dropwizard oscila entre 1 y 2, y Quarkus entre 0 y 1. Esto sugiere una excelente cohesión interna en las clases de ambos frameworks; es decir, los métodos encapsulados realmente utilizan los atributos de su propia clase.

DIT, NOC: Valores entre 0 y 1 como máximo para la profundidad de herencia (DIT), y de 0 absoluto para el número de hijos (NOC). Esto refleja jerarquías de herencia nulas o muy poco profundas, confirmando que en ambos repositorios se aplica estrictamente el principio de favorecer la composición en lugar de la herencia.

TLOC (Tamaño): Ambos frameworks trabajan con clases de un tamaño muy compacto y manejable en su base. El 75% de las clases de Dropwizard (su Q3) se sitúan entre 11 y 56 líneas de código físicas, mientras que Quarkus oscila entre 11 y 65 líneas, lo que evidencia una fuerte adherencia al Principio de Responsabilidad Única (SRP).

##  Tamaño por clases (Lorenz y Kidd)
Se analiza el tamaño estructural de las clases.

NA (Número de atributos): Ambos frameworks (Dropwizard y Quarkus) presentan un intervalo de 0-0 en su rango intercuartílico. Esto concuerda perfectamente con lo observado en las métricas previas y reafirma el estándar de diseño moderno en Java, donde el estado se mantiene oculto (atributos privados) y no se contabiliza en las métricas de atributos accesibles/públicos.

NM (Número de métodos): Observamos intervalos muy controlados, aunque Dropwizard muestra un rango ligeramente superior (de 2 a 9 métodos), frente a Quarkus (de 1 a 6 métodos). Esto indica que Dropwizard distribuye la funcionalidad de sus clases en un mayor número de métodos pequeños, mientras que el diseño subyacente de Quarkus requiere clases con menos métodos (muy focalizadas).

NOS (Número de sentencias): Los valores varían de forma reveladora. Dropwizard oscila entre 2 y 12 sentencias (un número muy bajo), mientras que Quarkus tiene el rango más alto y amplio (de 1.5 a 18 sentencias en su Q3). Esto indica claramente que, aunque las clases de Quarkus tienen menos métodos (NM), la lógica interna de esos métodos es mucho más densa y contiene más operaciones imperativas.

TLOC: Ambos frameworks trabajan con clases muy compactas. Dropwizard se sitúa entre las 11 y 56 líneas de código, y Quarkus repite con los valores ligeramente más altos (de 11 a 65 líneas). Estos valores reflejan clases muy manejables, alejándose totalmente del antipatrón de "clase Dios" en la inmensa mayoría (75%) del código fuente de ambos repositorios.

##  Métricas de métodos
Estas métricas reflejan la complejidad de los métodos individuales.

McCC (Complejidad ciclomática): Dropwizard tiene un rango fijo de 1-1 en su Q1-Q3, y Quarkus muestra un intervalo de 1-2. Esto indica que los métodos analizados no están "simplificados por error", sino que ambos frameworks aplican arquitecturas donde el código de los métodos es completamente lineal, delegando la lógica sin apenas usar ramificaciones (if/else, bucles).

TLOC: En Dropwizard y Quarkus los intervalos son minúsculos y casi idénticos: Dropwizard oscila entre 3 y 8 líneas de código, y Quarkus entre 3 y 7 líneas en el 75% de sus métodos. Esto reafirma que en el desarrollo moderno de microservicios, se escribe un altísimo volumen de métodos muy cortos y con una única responsabilidad, en contraposición a los métodos largos y complejos de otras metodologías de programación.



#  Conclusión de general convergencia


* **¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**

A nivel "micro" (Métodos y Herencia) SÍ convergen fuertemente: Los percentiles de ambos proyectos se alinean de manera casi idéntica en el diseño de bajo nivel. El Q3 de la Profundidad del Árbol de Herencia (DIT) es 1 en ambos casos, y la Complejidad Ciclomática (McCC) por método arroja un Q3 de 1 para Dropwizard y 2 para Quarkus.

A nivel "macro" (Complejidad general de la Clase y Paquete) NO convergen: Cuando analizamos métricas de volumen, especialmente al ponderar por líneas de código (TLOC), los estadísticos divergen significativamente. El Q3 de la complejidad de la clase (WMC) ponderada en Dropwizard es 23, mientras que en Quarkus se dispara hasta 55. Del mismo modo, el Q3 del número de sentencias (NOS) es mucho mayor en Quarkus (18) que en Dropwizard (12). Esta divergencia refleja que la naturaleza del dominio y el estilo arquitectónico impone tamaños estructurales muy diferentes.

Por este motivo, ni la media (que se distorsiona con facilidad) ni la mediana (que aplana los datos) se utilizan en la evaluación automatizada profesional. Los estadísticos robustos que realmente aportan valor para fijar Quality Gates son el Q3 (Percentil 75) y el Percentil 90.

* **¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**

Sí. De hecho, la evaluación automatizada basada en estadísticos no solo es posible, sino que constituye el pilar fundamental de la calidad en la industria moderna del software (dentro de las prácticas de Integración Continua o CI/CD). Como demostramos al analizar Dropwizard y Quarkus, es imposible exigir que el 100% de las clases de un proyecto tengan una complejidad nula. La evaluación automatizada utiliza estadísticos de posición, como el Q3 (Percentil 75), para establecer la "normalidad" del proyecto.

Extraer estadísticos de las métricas no es un mero ejercicio teórico. Es el paso previo y obligatorio para pasar de la "opinión subjetiva de un programador" a reglas matemáticas estrictas, medibles y ejecutables por una máquina, garantizando que la deuda técnica de un proyecto no crezca de forma descontrolada.

La automatización no solo evalúa un archivo aislado, sino el progreso estadístico de todo el proyecto a lo largo del tiempo. Las herramientas guardan la "línea base" (estadísticas del mes pasado) y calculan automáticamente si un nuevo cambio empeora la mediana de la complejidad o del acoplamiento. Si la estadística global se degrada, la herramienta rechaza el Pull Request aplicando la regla del Boy Scout: "deja el código siempre un poco mejor de lo que lo encontraste".

* **¿Los valores de las métricas pueden depender de los tipos de software?**

Sí. Los valores de las métricas de software no son universales ni absolutos; están profundamente condicionados por el dominio del problema, el estilo arquitectónico y las tecnologías o frameworks utilizados.

Un valor estadístico que en un tipo de proyecto se considera un antipatrón o Code Smell, en otro tipo de software puede ser el estándar de diseño correcto y esperado.

Por estos motivos, la configuración de la calidad del código no puede ser "talla única". Las herramientas de análisis estático (como SonarQube) proporcionan umbrales por defecto, pero el equipo de arquitectura debe adaptar siempre esos estadísticos (Quality Gates) al contexto tecnológico del proyecto. Juzgar un sistema de Inteligencia Artificial en Python con las mismas métricas que un microservicio web en Java conduciría a falsos positivos y evaluaciones erróneas de la Deuda Técnica.

* **¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**

Sí. En ingeniería de software existe una máxima respaldada por la Ley de Conway: "Las organizaciones que diseñan sistemas están abocadas a producir diseños que son copias de sus estructuras de comunicación".

Un proceso inmaduro (sin revisiones de código cruzadas, sin integración continua, o con plazos de entrega poco realistas impuestos por negocio) obligará a los desarrolladores a tomar atajos. Esto se traducirá inevitablemente en la aparición de "Deuda Técnica", que en nuestro Excel se manifestaría como un aumento drástico del acoplamiento y de clases gigantescas. Por el contrario, un proceso robusto (metodologías ágiles, Code Reviews estrictas y evaluación automatizada en cada commit) actúa como un filtro protector que impide que el código frágil llegue a la rama principal.
