| Nombre medida 1      | Lenguajes de Programación |
|----------------------|---------------------------|
| Propósito            | Evaluar la versatilidad de la herramienta para adaptarse a distintos ecosistemas tecnológicos y proyectos políglotas |
| Método de aplicación | Revisión de la documentación técnica oficial de los proveedores |
| Medición fórmula     | Conteo absoluto de lenguajes soportados oficialmente ( ∑ lenguajes) |
| Interpretación       | A mayor número, mayor capacidad de la herramienta para unificar el análisis de calidad en empresas con múltiples tecnologías |
| Tipo escala          | Absoluta |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Documentación oficial de SonarQube, Codacy y DeepSource |



| Nombre medida 2      | Integración con repositorios |
|----------------------|------------------------------|
| Propósito            | Determinar la capacidad de la herramienta para acoplarse automáticamente al flujo de Integración Continua (CI) |
| Método de aplicación | Verificación de compatibilidad con plataformas de control de versiones |
| Medición fórmula     | Lista de plataformas compatibles (GitHub, GitLab, Bitbucket, etc.) |
| Interpretación       | A mayor compatibilidad, menor fricción para implantar la herramienta en los flujos de trabajo (Pull Requests) del equipo |
| Tipo escala          | Nominal |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Especificaciones de integración del producto |


| Nombre medida 3      | Arquitectura/Despliegue |
|----------------------|-------------------------|
| Propósito            | Identificar los requisitos de infraestructura y mantenimiento para adoptar la herramienta en una organización |
| Método de aplicación | Análisis de las opciones de instalación y arquitectura ofrecidas |
| Medición fórmula     | Clasificación categórica (SaaS Cloud / On-Premise Independiente / Ambas) |
| Interpretación       | Define si el coste de mantenimiento de servidores recae en el cliente (Independiente) o en el proveedor (Cloud) |
| Tipo escala          | Nominal |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Planes de precios y arquitectura de la herramienta |


| Nombre medida 4      | Métricas que calcula |
|----------------------|----------------------|
| Propósito            | Cuantificar la profundidad y exhaustividad del análisis estático realizado sobre el código fuente |
| Método de aplicación | Análisis del panel de control de la herramienta para contabilizar las métricas |
| Medición fórmula     | ∑ (Bugs + Vulnerabilities + Code Smells + Coverage + Duplications...) |
| Interpretación       | Un mayor número implica un análisis técnico más minucioso, permitiendo detectar un rango más amplio de problemas estructurales |
| Tipo escala          | Absoluta |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Panel de control (Dashboards) y documentación técnica |


| Nombre medida 5      | Caracteristicas que evalua |
|----------------------|----------------------------|
| Propósito            | Conocer las dimensiones globales de calidad (ejes de evaluación) sobre las que la herramienta agrupa sus incidencias |
| Método de aplicación | Revisión del modelo de calidad interno de la herramienta |
| Medición fórmula     | Conteo absoluto de categorías de calidad ( ∑ Reliability, Security, Maintainability, etc.) |
| Interpretación       | Refleja el grado de adherencia de la herramienta a estándares internacionales de calidad de software como la norma ISO/IEC 25010 |
| Tipo escala          | Absoluta |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Modelo de calidad definido por la herramienta |


| Nombre medida 6      | Configuración de reglas |
|----------------------|-------------------------|
| Propósito            | Evaluar la flexibilidad de la herramienta para adaptarse a los estándares y umbrales de exigencia específicos del equipo |
| Método de aplicación | Verificación de funcionalidades de personalización (creación de Quality Profiles/Gates) |
| Medición fórmula     | Variable categórica (Altamente configurable / Configuración básica / No configurable) |
| Interpretación       | Una mayor configurabilidad evita bloquear desarrollos por reglas que no aplican al contexto específico del proyecto |
| Tipo escala          | Ordinal |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Interfaz de administración / Archivos de configuración (.toml, .yml) |


| Nombre medida 7      | Exportación de resultados |
|----------------------|---------------------------|
| Propósito            | Comprobar la interoperabilidad de los datos de calidad para auditorías, backups o integración con herramientas de Business Intelligence |
| Método de aplicación | Revisión de las funcionalidades de exportación y la API |
| Medición fórmula     | Conteo y listado de formatos de salida soportados ( ∑ formatos) |
| Interpretación       | Más formatos y acceso a API garantizan que los datos no queden atrapados en la plataforma del proveedor |
| Tipo escala          | Nominal (Lista) y Absoluta (Conteo) |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Documentación de la API y funciones de reporte de la plataforma |

| Nombre medida 8      | Indicadores gráficos |
|----------------------|----------------------|
| Propósito            | Medir la capacidad de la herramienta para representar visualmente grandes volúmenes de datos complejos de forma intuitiva |
| Método de aplicación | Análisis visual e interacción con el panel de control |
| Medición fórmula     | Conteo absoluto de tipos de gráficos diferentes (Treemaps, barras, velocímetros, anillos, etc.) |
| Interpretación       | Una mayor riqueza gráfica reduce el tiempo que necesita un gestor para comprender el estado de salud del proyecto |
| Tipo escala          | Absoluta |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Interfaz de Usuario (UI) de los cuadros de mando |

| Nombre medida 9      | Analiza la deuda técnica |
|----------------------|--------------------------|
| Propósito            | Determinar si la plataforma es capaz de transformar los fallos de código en una estimación de coste temporal/económico |
| Método de aplicación | Verificación de la funcionalidad de cálculo de deuda en la plataforma |
| Medición fórmula     | Variable dicotómica (Sí / No) |
| Interpretación       | Si la herramienta soporta esta función ("Sí"), permite a los directores de proyecto planificar tiempos para refactorización (Remediation time) |
| Tipo escala          | Nominal (Dicotómica) |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Especificaciones de análisis estático del proveedor |

| Nombre medida 10     | Gestiona Falsos Positivos |
|----------------------|---------------------------|
| Propósito            | Evaluar la capacidad del sistema para permitir la intervención humana frente a errores del analizador automático |
| Método de aplicación | Simulación del marcado de una incidencia como "Falso Positivo" o "Ignorado" |
| Medición fórmula     | Variable dicotómica (Sí / No) |
| Interpretación       | "Sí" es fundamental; reduce la frustración del equipo de desarrollo al evitar bloqueos injustificados en el servidor de CI |
| Tipo escala          | Nominal (Dicotómica) |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Flujo de trabajo (Workflow) de incidencias en la herramienta |

| Nombre medida 11     | Tipo de Licencia |
|----------------------|------------------|
| Propósito            | Identificar las barreras económicas y legales para la adopción y uso de la herramienta |
| Método de aplicación | Revisión de los términos de servicio comerciales |
| Medición fórmula     | Clasificación legal (Open Source, Propietaria, Comercial) |
| Interpretación       | Establece el modelo de pago y los derechos sobre el software instalado (fundamental para repositorios públicos vs. privados) |
| Tipo escala          | Nominal |
| Tipo medida          | Directa / Base |
| Fuente de medición   | Página oficial de Precios y Licencias (EULA) |
