# PG_C04 – Componentes del sistema

## 1. Descripción general

El sistema implementa el patrón de diseño creacional **Pool Object**, cuyo objetivo es gestionar un conjunto de objetos reutilizables mediante un mecanismo controlado de adquisición y liberación.

El proyecto ha sido desarrollado bajo integración continua utilizando GitHub Actions y validado mediante pruebas unitarias con cobertura del 100%.

---

## 2. Identificación de componentes

### 2.1 ReusablePool

**Responsabilidad:**
Gestionar la adquisición y liberación de objetos reutilizables.

**Funcionalidad principal:**
- Control del estado de los objetos disponibles.
- Gestión del ciclo de vida de los recursos.

**Relación con el patrón:**
Es el componente central del patrón Pool Object.

**Aspectos de mantenibilidad:**
- Cobertura del 100%.
- Validación automática tras cada commit.
- Bajo número de defectos detectados en CI.

---

### 2.2 Pool (clase base)

**Responsabilidad:**
Definir la estructura general del pool de objetos.

**Funcionalidad principal:**
- Inicialización de recursos.
- Gestión interna de instancias.

**Aspectos relevantes:**
- Diseño simple.
- Separación clara de responsabilidades.

---

### 2.3 ReusablePoolTest

**Responsabilidad:**
Validar el comportamiento funcional del sistema.

**Características:**
- Pruebas unitarias completas.
- Cobertura del 100% validada mediante Codecov.
- Integración automática en GitHub Actions.

---

## 3. Identificación de defectos detectados

A partir de la pestaña Actions se observa:

- 10 ejecuciones de workflow.
- 1 ejecución inicial fallida durante la creación del archivo de configuración.
- Resto de ejecuciones exitosas.

Esto indica que los defectos detectados fueron de configuración inicial y fueron corregidos rápidamente en commits posteriores.

---

## 4. Evaluación de mantenibilidad

La mantenibilidad del sistema se evalúa mediante:

- Número total de commits: 78.
- Integración continua automática.
- Tasa de éxito de integración cercana al 100%.
- Cobertura completa del código.

Según estos indicadores, el sistema presenta un nivel adecuado de mantenibilidad dentro del alcance de la práctica.

---

## 5. Relación con ISO 9126

Los componentes analizados contribuyen principalmente a los siguientes atributos de calidad:

- **Mantenibilidad:** Validación continua y cobertura completa.
- **Fiabilidad:** Pruebas automatizadas en cada integración.
- **Funcionalidad:** Correcta implementación del patrón Pool Object.

La ausencia de herramientas de análisis estático limita la evaluación de atributos como seguridad o complejidad estructural avanzada.