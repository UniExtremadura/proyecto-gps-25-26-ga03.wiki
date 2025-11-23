
**Índice**

---

# Introducción

En este informe se documenta la **implementación del flujo de trabajo Gitflow** y la **configuración de la integración continua (CI)** en el proyecto *UnderSounds*.

El objetivo principal ha sido enlazar el **entorno de gestión de tareas (Jira)** con el **repositorio Git** y el sistema de **CI/CD**, garantizando que cada requisito (historia de usuario) se implemente en una rama independiente y se integre de forma controlada en la rama principal.

La práctica ha permitido al equipo:

- Familiarizarse con el uso de **Git** como sistema de control de versiones distribuido.
- Aplicar el flujo de trabajo **Gitflow** para organizar el desarrollo.
- Configurar un sistema de **Integración Continua** que ejecute pruebas y validaciones automáticas en cada commit/pull request.
- Relacionar las tareas de Jira con los commits y ramas del repositorio.

---

## Configuración del entorno

Se han realizado las siguientes configuraciones:

- **Repositorio GitHub**:
    - Se crearon varios repositorios compartidos, uno por cada servicio del proyecto: Usuarios, Contenido, Frontend y Estadísticas.
    - Se definieron las ramas principales:
        - `main`: rama estable y protegida.
        - `develop`: rama de integración de requisitos.
        - `UHXX`: ramas específicas para cada Historia de Usuario. Se crean desde develop.
- **Protección de ramas**:
    - Se configuró la protección de `main` para que solo se pueda hacer merge mediante **pull requests**.
    - Cada pull request requiere al menos una aprobación de otro miembro del equipo.
- **Integración con Jira**:
    - Los commits se nombran siguiendo la codificación de tareas en Jira (ejemplo: `GPS-XX "Nombre de la subtarea"`).
    - Esto permite enlazar automáticamente el progreso en Jira con el repositorio.

---

## **Informes**

A continuación se incluyen los informes generados en Jira. Al igual que en la entrega anterior, el informe más relevante para el análisis del progreso del proyecto es el **diagrama de flujo acumulado**. 

### Diagrama de flujo acumulado

<img width="1604" height="559" alt="diagrama" src="https://github.com/user-attachments/assets/11a51762-2a14-4a98-b890-8d32a794c7ce" />


---

## **Acta de reuniones**

## ACTA DE REUNIÓN 1

**Fecha:** 15/10/2025  
**Proyecto:** UnderSounds  
**Lugar:** Aula Novell  
**Hora de inicio:** 9:30  
**Hora de finalización:** 11:30  

**Asistentes:**  
- Javier Crespo  
- Enrique Márquez  
- Lucas González  
- Jorge Carrasco  

### Orden del día:
1. Revisión de la entrega anterior.  
2. Identificación de mejoras necesarias.  
3. Planificación del Sprint 1.  

### Desarrollo de la reunión:
- Se revisó la entrega anterior del proyecto y se identificaron puntos a mejorar en organización, estimación y coordinación técnica.  
- Se definió la estrategia del **Sprint 1**, centrado en la navegación principal, autenticación y estructura básica del sistema.  
- Se analizaron dependencias críticas para evitar bloqueos (especialmente REQ-09, REQ-16 y REQ-21).  

### Conclusiones y acuerdos:
- La entrega anterior se valida para continuar la siguiente fase.  
- Inicio oficial del Sprint 1.  
- Organización de tareas iniciales en Jira.  

---

## ACTA DE REUNIÓN 2

**Fecha:** 22/10/2025  
**Proyecto:** UnderSounds  
**Lugar:** Aula Novell  
**Hora de inicio:** 9:30  
**Hora de finalización:** 11:30  

**Asistentes:**  
- Javier Crespo  
- Enrique Márquez  
- Lucas González  
- Jorge Carrasco  

### Orden del día:
1. Sprint Review del Sprint 1.  
2. Sprint Retrospective.  
3. Planificación del Sprint 2.  

### Desarrollo de la reunión:
- Se validaron las funcionalidades completadas: navegación principal, login, registro, acceso a perfil y estructura base.  
- La retrospectiva mostró necesidad de mejorar la sincronización de commits y la estimación de tiempo.  
- Se planificó el **Sprint 2**, centrado en búsqueda, filtrado y primeras funcionalidades de reproducción.  

### Conclusiones y acuerdos:
- Sprint 1 completado correctamente.  
- Se acordaron mejoras en la organización interna.  
- Inicio del Sprint 2.  

---

## ACTA DE REUNIÓN 3

**Fecha:** 29/10/2025  
**Proyecto:** UnderSounds  
**Lugar:** Aula Novell  
**Hora de inicio:** 9:30  
**Hora de finalización:** 11:30  

**Asistentes:**  
- Javier Crespo  
- Enrique Márquez  
- Lucas González  
- Jorge Carrasco  

### Orden del día:
1. Sprint Review del Sprint 2.  
2. Sprint Retrospective.  
3. Planificación del Sprint 3.  

### Desarrollo de la reunión:
- Se validaron las funcionalidades completadas en Sprint 2: búsqueda y filtrado de artistas, canciones y merchandising.  
- Se observó una mejora en coordinación y uso de Gitflow respecto al Sprint 1.  
- Se planificó el **Sprint 3**, centrado en favoritos, estadísticas, perfil avanzado y flujo de compra.  

### Conclusiones y acuerdos:
- Sprint 2 completado satisfactoriamente.  
- Dependencias revisadas para Sprint 3.  
- Inicio del Sprint 3.  

---

## ACTA DE REUNIÓN 4

**Fecha:** 05/11/2025  
**Proyecto:** UnderSounds  
**Lugar:** Aula Novell  
**Hora de inicio:** 9:30  
**Hora de finalización:** 11:30  

**Asistentes:**  
- Javier Crespo  
- Enrique Márquez  
- Lucas González  
- Jorge Carrasco  

### Orden del día:
1. Sprint Review del Sprint 3.  
2. Sprint Retrospective.  
3. Revisión de tareas incompletas.  
4. Propuesta de Sprint adicional.  

### Desarrollo de la reunión:
- Sprint 3 completó favoritos, recomendaciones, estadísticas y parte del flujo de pago.  
- Varias tareas quedaron incompletas debido a su complejidad.  
- Se identificó la necesidad de realizar un **Sprint 4 reducido** para finalizar el resto de requisitos.  

### Conclusiones y acuerdos:
- Sprint 3 completado parcialmente.  
- Jira actualizado con tareas pendientes.  
- Aprobado un Sprint adicional.  

---

## ACTA DE REUNIÓN 5

**Fecha:** 12/11/2025  
**Proyecto:** UnderSounds  
**Lugar:** Aula Novell  
**Hora de inicio:** 9:30  
**Hora de finalización:** 11:30  

**Asistentes:**  
- Javier Crespo  
- Enrique Márquez  
- Lucas González  
- Jorge Carrasco  

### Orden del día:
1. Sprint Review del Sprint 4.  
2. Finalización de requisitos pendientes.  
3. Validación final del sistema.  
4. Preparación de documentación para entrega.  

### Desarrollo de la reunión:
- Sprint 4 permitió finalizar los requisitos pendientes del Sprint 3, especialmente flujo de pago, estadísticas y mejoras de estabilidad.  
- Se validó el cumplimiento completo de todos los criterios de aceptación.  
- Se asignaron las tareas finales de documentación.  

### Conclusiones y acuerdos:
- Sistema completado totalmente.  
- Proyecto listo para la entrega final.  
- No se programan más reuniones (cierre del proyecto).  

**Información del proyecto en Jira**

- [**[Enlace al proyecto en Jira](https://jorgecf.atlassian.net/jira/software/projects/GPS/summary)**](https://jorgecf.atlassian.net/jira/software/projects/GPS/summary)