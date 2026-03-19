## Conclusiones SonarQube
SonarQube se consolida como una de las plataformas de análisis estático continuo (SAST) más maduras, robustas y completas del mercado. Su principal fortaleza reside en su enfoque integral de la calidad, estructurando sus métricas en tres pilares fundamentales: Fiabilidad, Seguridad y Mantenibilidad.
A diferencia de otras herramientas más superficiales, SonarQube destaca por su capacidad para cuantificar los problemas arquitectónicos (Code Smells) traduciéndolos a Deuda Técnica medida en tiempo real de remediación, lo que resulta invaluable para la planificación y gestión de proyectos.
Además, su sistema de Quality Gates (Puertas de Calidad) permite establecer políticas de aprobación estrictas y automatizadas que evitan el despliegue de código deficiente.
Por último, la flexibilidad de su arquitectura y su excelente representación gráfica de los datos, convierten a SonarQube en una herramienta indispensable tanto para repositorios académicos y de código abierto, como para entornos corporativos de alta exigencia.




## Conclusiones Codacy
Codacy es una herramienta útil para analizar la calidad del código de manera automática. Puede detectar errores, duplicaciones y problemas de estilo. También evalúa métricas como problemas y cobertura. Lo que la hace destacar es que soporta muchos lenguajes de programación y se integra fácilmente con plataformas como GitHub, GitLab o Bitbucket. Esto significa que se puede incorporar sin dificultad en el flujo de trabajo. Además, ofrece paneles de control claros y opciones para personalizar y gestionar reglas, lo que facilita el trabajo en equipo y se adapta a diferentes estándares de desarrollo.

Sin embargo, Codacy tiene limitaciones en algunas métricas avanzadas. Por ejemplo, no es tan efectiva en la seguridad, la fiabilidad o el análisis de la deuda técnica como otras herramientas como SonarQube. A veces, también requiere configuraciones adicionales para el coverage. Por eso, aunque es una buena solución para mejorar la calidad del software y la productividad, en algunos casos es recomendable usar otras herramientas junto con Codacy para obtener un análisis más completo de la calidad del código.






## Conclusión de general 
Tanto Codacy como SonarQube son referentes indiscutibles en el ecosistema del análisis estático de código (SAST), pero parten de filosofías de diseño distintas. Codacy brilla como una herramienta ágil y agregadora.
Sin embargo, tras la evaluación comparativa, hemos decidido seleccionar SonarQube como la herramienta principal para la auditoría de este proyecto por los siguientes motivos clave:

- **Profundidad en la Deuda Técnica:** Mientras que Codacy se centra mucho en el estilo y el 'linting', SonarQube destaca por su capacidad de traducir los Code Smells en tiempo estimado de remediación. Esta cuantificación permite a los gestores del proyecto tomar decisiones objetivas sobre cuándo refactorizar.

- **Rigor de los Quality Gates:** El sistema de 'Puertas de Calidad' de SonarQube es el estándar de la industria. Permite bloquear de forma estricta y nativa cualquier despliegue si el código nuevo no cumple con umbrales críticos

- **Foco en la Seguridad Integral:** La separación visual y estructural que hace SonarQube entre Bugs y Vulnerabilidades ofrece una visión mucho más madura para un entorno corporativo que el enfoque generalista de 'Issues' de Codacy.

En definitiva, aunque Codacy es una herramienta excepcional para estandarizar convenciones de escritura en equipos dinámicos, SonarQube proporciona una auditoría arquitectónica y de seguridad mucho más profunda, alineándose perfectamente con los objetivos de calidad, medición y rigor técnico exigidos en el desarrollo de software avanzado."
