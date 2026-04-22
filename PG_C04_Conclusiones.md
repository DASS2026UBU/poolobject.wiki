## ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?

El proceso de medición es fundamental y altamente útil. Proporciona una base objetiva y cuantitativa para identificar áreas críticas del código. Sin las métricas, la detección de defectos dependería exclusivamente de la intuición del programador o de revisiones manuales, lo cual es inviable en proyectos de gran escala como Freeplane. Las métricas actúan como un "radar" que señala dónde es más probable que existan problemas de mantenibilidad.

## ¿Ayudan las métricas a localizar defectos de código?
Los defectos más sencillos de identificar son aquellos relacionados con el tamaño y la complejidad estructural.

    · Large Class y Long Method: Se detectan directamente con valores altos de NLOC y VG.

    · Data Class: Es fácil de identificar mediante la relación entre el número de atributos (NOA) y una complejidad ciclomática casi nula (WMC ≈ NM).

    · Lazy Class: Se detecta por valores de NLOC y WMC extremadamente bajos en clases que no son interfaces.

## ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica

Los defectos semánticos o de diseño lógico son los más complejos.

    · Incomplete Library Class: Las métricas solo muestran "clases de utilidad" (NOM alto, NOA 0), pero no pueden saber si esa clase existe porque una librería externa es deficiente.

    · Divergent Change: Requiere analizar el histórico de cambios (commits) para ver si una clase se modifica por múltiples razones distintas; una foto estática del código no es suficiente.

## Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

InCode es una herramienta de análisis estático fuertemente orientada al diseño y a la arquitectura de software, basada en las heurísticas de Lanza y Marinescu.

    · Enfoque directo en "Bad Smells" de diseño: Su mayor fortaleza es que no solo escupe números (métricas), sino que aplica fórmulas internas para diagnosticar directamente defectos complejos del catálogo de Martin Fowler (ej. God Class, Feature Envy, Data Class).

    · Evaluación del Diseño Orientado a Objetos: Es excepcional analizando las relaciones entre entidades. Detecta muy bien problemas de falta de cohesión (métodos que no tienen relación entre sí) y alto acoplamiento (clases que dependen excesivamente de otras).

    · Nivel de abstracción alto: Permite al desarrollador ver problemas arquitectónicos globales en lugar de perderse en errores de sintaxis o formato.

## Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de códig0?

PMD es un analizador estático de código fuente basado en un motor de reglas altamente configurable, muy centrado en las buenas prácticas de programación.

    · Detección exhaustiva a bajo nivel (Micro-diseño): Es brillante encontrando código muerto, variables no utilizadas, condicionales innecesariamente complejos (High Cyclomatic Complexity) y malos manejos de excepciones.

    · El módulo CPD (Copy/Paste Detector): Es el estándar de la industria para detectar el defecto de Duplicated Code (Código duplicado). Su algoritmo basado en tokens detecta clones incluso si se han cambiado los nombres de las variables.

    · Mantenimiento e integración: Es un proyecto vivo, de código abierto, con plugins actualizados para cualquier IDE (Eclipse, IntelliJ) y fácil de integrar en pipelines automatizados (Maven, Gradle, SonarQube).

    · Alta personalización: Permite activar, desactivar y ajustar reglas específicas según las necesidades del proyecto para evitar ruido.Detección exhaustiva a bajo nivel (Micro-diseño): Es brillante encontrando código muerto, variables no utilizadas, condicionales innecesariamente complejos (High Cyclomatic Complexity) y malos manejos de excepciones.
