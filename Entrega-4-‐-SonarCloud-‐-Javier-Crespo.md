# Trabajo Práctico 4 – Evaluación de Calidad con SonarCloud
**Gestión de Proyectos Software** **Nombre:** Javier Crespo Gómez

---

## 1. Introducción

El objetivo de este trabajo práctico fue analizar la **calidad del código** del proyecto utilizando **SonarCloud**, identificar las incidencias más relevantes y aplicar correcciones siguiendo las prácticas de desarrollo indicadas en la asignatura.

El análisis incluyó métricas clave como **Maintainability**, **Reliability** y **Duplications**, y se realizó una comparación entre el estado inicial y final del proyecto tras la resolución de las *issues* seleccionadas.

---

## 2. Repositorios

- **Repositorio GitHub (fork):** https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4.git

- **Proyecto SonarCloud:** https://sonarcloud.io/project/overview?id=javiercresp_undersounds_GPS2025_GA03_contenido_P4

---

## 3. Primer Análisis en SonarCloud

Antes de aplicar ninguna corrección, se ejecutó un primer análisis automático mediante GitHub Actions. Los resultados iniciales del análisis fueron los siguientes:

| Métrica | Valor Inicial |
| :--- | :--- |
| **Reliability** | 23 issues |
| **Maintainability** | 227 issues |
| **Duplications** | 12.1% |
| **Security** | 0 issues |
| **Security Hotspots** | 5 |
| **Coverage** | 0% (no requerido en esta práctica) |

Este análisis inicial sirve como **referencia** para evaluar la mejora obtenida tras aplicar los cambios.

---

# Issues Resueltas – SonarCloud

Durante el proceso se seleccionaron incidencias de distintos tipos para cubrir diferentes dimensiones de calidad del software. Todas ellas fueron corregidas con **commits independientes**, facilitando la trazabilidad y el seguimiento de cada cambio.

A continuación se describen las *issues* resueltas, junto con su justificación y el efecto de la corrección en el proyecto.

---

## Issue #1: Uso de funciones globales no recomendadas (parseInt)

**Severidad:** Low  
**Tipo:** Code Smell (Maintainability)

### Descripción del Problema
El proyecto utilizaba funciones globales antiguas para conversión numérica. SonarCloud recomendaba sustituirlas por alternativas modernas.

### Solución Aplicada
Se reemplazaron las llamadas globales por versiones más apropiadas, eliminando las advertencias y mejorando la claridad del código.

### Commit
[fix: SONAR RULE, sustituir parseInt por Number.parseInt para cumplir la regla de SonarCloud](https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4/commit/1a7307d65d1268d5a6a43fe828a6a7f5b704de3b)

---

## Issue #2: Uso incorrecto de isNaN en validaciones numéricas

**Severidad:** Low  
**Tipo:** Bug (Reliability)

### Descripción del Problema
SonarCloud detectaba validaciones numéricas potencialmente confusas, ya que podían producir resultados inesperados.

### Solución Aplicada
Se actualizaron las comprobaciones para mejorar la fiabilidad de estas validaciones y eliminar las incidencias relacionadas.

### Commit
[fix: SONAR RULE, sustituir isNaN por Number.isNaN para mejorar fiabilidad según SonarCloud](https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4/commit/b988f16e0861b79a6a48abbaa657c6da145e2c83)

---

## Issue #3: Uso de var en lugar de let / const

**Severidad:** High  
**Tipo:** Code Smell (Maintainability)

### Descripción del Problema
El uso de `var` afectaba a la claridad y seguridad del código, ya que no respetaba el ámbito de bloque.

### Solución Aplicada
Se actualizaron todas las declaraciones relevantes, reduciendo la **deuda técnica** y mejorando la legibilidad.

### Commit
[fix: SONAR RULE, eliminar duplicación de paginación en CommentsService](https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4/commit/0cd741f82940c64b6fc5e42038697ec91b78cd4a)

---

## Issue #4: Complejidad cognitiva demasiado alta en una función

**Severidad:** High  
**Tipo:** Code Smell (Maintainability / Cognitive Complexity)

### Descripción del Problema
Una función del servicio de productos superaba el límite de complejidad permitido por SonarCloud, dificultando su comprensión y mantenimiento.

### Solución Aplicada
Se reorganizó la función dividiéndola en **unidades más pequeñas y claras**, reduciendo su complejidad cognitiva al nivel permitido y facilitando su mantenimiento.

### Commit
[fix: SONAR RULE, sustituir var por const/let para mejorar mantenibilidad según SonarCloud](https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4/commit/f6fa35c010f8562a1045641eb586578262a53d69)

---

## Issue #5: Código duplicado en el servicio de comentarios

**Severidad:** Medium  
**Tipo:** Code Smell (Maintainability / Duplications)

### Descripción del Problema
SonarCloud detectó repetición de lógica en distintos *endpoints* del servicio de comentarios.

### Solución Aplicada
Se extrajo la lógica común a una **función auxiliar**, reduciendo duplicaciones internas y mejorando la estructura general del módulo.

### Commit
[fix: SONAR, reducir la complejidad cognitiva de merchMerchIdPATCH según SonarCloud](https://github.com/javiercresp/undersounds_GPS2025_GA03_contenido_P4/commit/8276cfe0d14d9ab4a9f5d22fd583a5687bafa9d3)

---

## 4. Evolución del Proyecto en SonarCloud

Una vez aplicadas todas las correcciones, se realizó un segundo análisis en SonarCloud para verificar la mejora del proyecto.

| Métrica | Situación Inicial | Situación Final | Mejora |
| :--- | :--- | :--- | :--- |
| **Reliability** | 23 issues | **12 issues** | Reducción de 11 |
| **Maintainability** | 227 issues | **177 issues** | Reducción de 50 |
| **Duplications** | 12.1% | **12.2%** | Variación mínima |

A pesar de que el porcentaje de duplicación apenas varió (12.1% a 12.2%), sí se **redujo la duplicación interna** en servicios clave como el de comentarios, tal como se documentó en la corrección de la *Issue #5*.

La disminución global de incidencias demuestra una **mejora significativa** en la calidad del código, especialmente en **Maintainability** y **Reliability**.

---

## 5. Conclusiones

El uso de SonarCloud permitió identificar problemas relevantes de calidad en el proyecto, algunos de ellos difíciles de detectar manualmente.

Durante el desarrollo de esta práctica se consiguió:

* Reducir de forma significativa los problemas de **Maintainability** y **Reliability**.
* Refactorizar funciones con alta **complejidad cognitiva**.
* Reducir duplicaciones en módulos clave.
* Mejorar la claridad y consistencia del código.
* Mantener una **trazabilidad clara** mediante *commits* específicos por *issue*.

El resultado final es un proyecto con una calidad interna superior y una deuda técnica menor, cumpliendo los objetivos establecidos para este trabajo práctico.