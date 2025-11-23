
**Índice**

---

# Introducción

En este informe se documenta la **implementación del flujo de trabajo Gitflow** y la **configuración de la integración continua (CI)** en el proyecto *UnderSounds*.

El objetivo principal ha sido enlazar el **entorno de gestión de tareas (Jira)** con el **repositorio Git** y el sistema de **CI/CD**, garantizando que cada requisito (Historia de Usuario / Caso de Uso) se implemente en una rama independiente y se integre de forma controlada en la rama principal.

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

![image.png](attachment:89de4b2a-876e-4ccd-aae7-58e363a5e4d6:image.png)

---

## **Acta de reuniones**

---

**Información del proyecto en Jira**

- [**[Enlace al proyecto en Jira](https://jorgecf.atlassian.net/jira/software/projects/GPS/summary)**](https://jorgecf.atlassian.net/jira/software/projects/GPS/summary)