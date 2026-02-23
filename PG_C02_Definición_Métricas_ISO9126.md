
| Nombre medida 1      | Cobertura de líneas      |
|----------------------|--------------------------|
| Propósito            |Evaluar el grado en que el código fuente ha sido ejecutado por la batería de pruebas.|               |
| Método de aplicación |Ejecutar el workflow de pruebas con Maven y analizar el reporte generado por Codecov.                          |
| Medición fórmula     |Cobertura (%) = (Líneas cubiertas / Líneas totales) × 100                          |
| Interpretación       |Valores cercanos a 100% indican alta calidad estructural del conjunto de pruebas.                          |
| Tipo escala          |Escala de razón (0–100%)                          |
| Tipo medida          |Cuantitativa continua                          |
| Fuente de medición   |Codecov – https://codecov.io/gh/dandaluz4/poolobject                          |



| Nombre medida 2      | Número total de commits						  |
|----------------------|--------------------------|
| Propósito            | Medir el esfuerzo invertido en el desarrollo del proyecto.                         |
| Método de aplicación | Revisión del historial de commits del repositorio.                         |
| Medición fórmula     | Conteo total de commits registrados.                         |
| Interpretación       | Un número elevado refleja proceso iterativo y desarrollo incremental.                         |
| Tipo escala          | Escala de razón                         |
| Tipo medida          | Cuantitativa discreta                         |
| Fuente de medición   | Historial GitHub – https://github.com/dandaluz4/poolobject/commits                         |


| Nombre medida 3      | Número de ejecuciones de GitHub Actions						  |
|----------------------|--------------------------|
| Propósito            |Evaluar la frecuencia de validación automática del código.                         |
| Método de aplicación |Revisión de la pestaña Actions del repositorio.                          |
| Medición fórmula     |Conteo de workflows ejecutados.                         |
| Interpretación       |Un mayor número indica control continuo del proceso.                          |
| Tipo escala          |Escala de razón                          |
| Tipo medida          |Cuantitativa discreta                          |
| Fuente de medición   |GitHub Actions – https://github.com/dandaluz4/poolobject/actions                          |


| Nombre medida 4      |Número de builds fallidas 						  |
|----------------------|--------------------------|
| Propósito            |Medir defectos detectados durante el proceso de integración continua.                          |
| Método de aplicación |Análisis del historial de ejecuciones fallidas en GitHub Actions.                          |
| Medición fórmula     |Conteo de ejecuciones con estado “failed”.                          |
| Interpretación       |Un número reducido indica estabilidad del proceso.                          |
| Tipo escala          |Escala de razón                         |
| Tipo medida          |Cuantitativa discreta                          |
| Fuente de medición   |GitHub Actions                          |


| Nombre medida 5      |Número total de pruebas unitarias 						  |
|----------------------|--------------------------|
| Propósito            |Evaluar la amplitud del conjunto de pruebas implementado.                          |
| Método de aplicación |Revisión del fichero ReusablePoolTest.java.                          |
| Medición fórmula     |Conteo total de métodos anotados con @Test.                          |
| Interpretación       |Un mayor número de pruebas aumenta la probabilidad de detectar defectos.                          |
| Tipo escala          |Escala de razón                          |
| Tipo medida          |Cuantitativa discreta                          |
| Fuente de medición   |Código fuente del repositorio                          |


| Nombre medida 6      |Tasa de éxito de integración continua						  |
|----------------------|--------------------------|
| Propósito            |Medir la estabilidad del proceso de integración.                          |
| Método de aplicación |Comparar ejecuciones exitosas frente a totales.                          |
| Medición fórmula     |Tasa éxito (%) = (Builds exitosas / Builds totales) × 100                          |
| Interpretación       |Valores cercanos a 100% indican proceso estable.                          |
| Tipo escala          |Escala de razón                          |
| Tipo medida          |Cuantitativa continua                          |
| Fuente de medición   |GitHub Actions                          |

| Nombre medida 7     | Número de colaboradores activos						  |
|----------------------|--------------------------|
| Propósito            |Medir el grado de participación en el trabajo en equipo.                          |
| Método de aplicación |Revisión de la sección Contributors.                          |
| Medición fórmula     |Conteo total de usuarios con commits.                          |
| Interpretación       |Un mayor número indica mayor colaboración.                          |
| Tipo escala          |Escala de razón                          |
| Tipo medida          |Cuantitativa discreta                          |
| Fuente de medición   |GitHub Insights – Contributors                          |