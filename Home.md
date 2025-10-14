# Entrega 1 – Planificación del proyecto

## Índice
- [Definición de la empresa de desarrollo software](#definición-de-la-empresa-de-desarrollo-software)
- [Definición del equipo de trabajo](#definición-del-equipo-de-trabajo)
- [Team charter](#team-charter)
- [Identificación del modelo del proceso de desarrollo](#identificación-del-modelo-del-proceso-de-desarrollo)
- [Definición del proceso de desarrollo](#definición-del-proceso-de-desarrollo)
- [Definición de la idea o producto](#definición-de-la-idea-o-producto)
- [Definición de los requisitos](#definición-de-los-requisitos)
  - [Requisitos funcionales](#requisitos-funcionales)
  - [Requisitos no funcionales](#requisitos-no-funcionales)
  - [Restricciones arquitectónicas](#restricciones-arquitectónicas)
  - [Matriz de trazabilidad](#matriz-de-trazabilidad)
- [Cálculo del esfuerzo del equipo](#cálculo-del-esfuerzo-del-equipo)
- [Priorización de los requisitos (MoSCoW)](#priorización-de-los-requisitos-moscow)
- [Estimación de los requisitos](#estimación-de-los-requisitos)
- [Estimación del proyecto](#estimación-del-proyecto)
- [Planificación (SCRUM)](#planificación-scrum)
- [Cálculo del coste del proyecto](#cálculo-del-coste-del-proyecto)
- [Gráficas de viabilidad](#gráficas-de-viabilidad)
- [Viabilidad por rol y general](#viabilidad-por-rol-y-general)
- [Gestión del tiempo](#gestión-del-tiempo)

---

## Definición de la empresa de desarrollo software
Adjunto Software Development es una empresa ficticia de desarrollo de software con sede en Cáceres, especializada en la creación de aplicaciones web y móviles personalizadas. Su equipo multidisciplinar combina experiencia en ingeniería de software, gestión de proyectos ágiles y diseño centrado en el usuario. La compañía se caracteriza por ofrecer soluciones innovadoras y escalables a clientes internacionales.

Actualmente, BandCamp, la reconocida plataforma social y de creación musical, ha contratado a —---- para la gestión integral de su nuevo proyecto de software, confiando en su capacidad técnica y en su enfoque en la calidad y la colaboración con el cliente.

## Definición del equipo de trabajo
- **Product Owner:** Jorge Carrasco Facundo  
- **Scrum Master:** Lucas González Salcedo  
- **Tech Leader:** Enrique Márquez García  
- **DevOps/QA:** Javier Crespo Gómez  

## Team charter
| Categoría | Acuerdo |
|---|---|
| Conexión y comunicación | Los miembros se conectarán a los canales de comunicación diariamente. Las comunicaciones diarias se harán mediante WhatsApp y las reuniones online mediante Discord. Las comunicaciones con el profesor se harán mediante clases prácticas, vía correo electrónico o Teams para reuniones telemáticas. El entorno para intercambiar información será GitHub. |
| Respuesta a mensajes | Las comunicaciones se responderán preferiblemente en un plazo de 24h, siendo variable en caso de fin de semana. |
| Ausencias previstas | En caso de que un miembro del equipo deba ausentarse durante más de tres o cuatro días, debe avisar al resto del equipo con antelación para poder dividir su parte del trabajo a los demás. |
| Ausencias no previstas | En caso de que alguien desaparezca varios días seguidos sin conocerse el motivo o no se implique lo suficiente en la actividad, primero se intentará contactar con él para encontrar una solución. Si no fuese posible, se contactará con el profesor. |
| Roles | Los roles asumidos para el equipo son Product Owner (Jorge), Scrum Master (Lucas), Tech Lead (Enrique) y DevOps/QA (Javier). |
| Tablero de tareas | La división de las tareas debe quedar especificada mediante la herramienta de gestión vista en la asignatura (presumiblemente Jira). Las tareas se consideran completadas cuando se especifiquen como tal en el tablero. |
| Compromiso | Cada tarea tiene un responsable y una fecha acordada. En caso de no poder completarla a tiempo, se debe avisar al resto del equipo, para poder reajustar la carga de trabajo entre todos. |
| Transparencia | Las decisiones importantes deben realizarse por consenso (o en caso de no alcanzarse, por mayoría absoluta). |

## Identificación del modelo del proceso de desarrollo
Para el desarrollo del proyecto hemos optado por utilizar el modelo de desarrollo SCRUM, ya que facilita la adaptación continua a los cambios y la entrega incremental de valor.

## Definición del proceso de desarrollo
Esta metodología se trata de un proceso iterativo e incremental que permite organizar el trabajo en iteraciones cortas llamadas sprints (cada uno durará entre 2 y 4 semanas), lo que mejora la planificación, y la detección rápida de problemas. Además, fomenta la colaboración entre los miembros del equipo y asegura que BandCamp pueda participar activamente en la evolución del producto, garantizando que el resultado final se ajuste a sus necesidades reales. 

## Definición de la idea o producto
BandCamp es una plataforma web que reúne a músicos y oyentes en un mismo espacio virtual. Los usuarios pueden explorar, comprar y reproducir la música que los artistas crean y suben a la plataforma. 

## Definición de los requisitos
Formato:  
**ÉPICA-XX** – Título • **REQ-XX** – Descripción • **Criterios de aceptación**

### Requisitos funcionales
**ÉPICA-01: Navegación por menú**  
- **REQ-01**: Acceder a *Canciones* desde el menú superior.  
- **REQ-02**: Acceder a *Artistas* desde el menú superior.  
- **REQ-03**: Acceder a *Perfil* desde el menú superior.  
- **REQ-04**: Acceder a *Merchandising* desde el menú superior.  
- **REQ-05**: Acceder a *Carrito* desde el menú superior.  

**ÉPICA-02: Footer y enlaces**  
- **REQ-06**: Enlaces a redes sociales en el pie.  
- **REQ-07**: Enlaces a secciones corporativas en el pie.  
- **REQ-08**: Botón “Back to top”.  

**ÉPICA-03: Usuarios, roles y permisos**  
- **REQ-09**: Registro como Artista/Oyente.  
- **REQ-10**: Alta de usuarios por administrador.  
- **REQ-11**: Listado de usuarios y roles.  
- **REQ-12**: Ver perfil propio.  
- **REQ-13**: Editar perfil.  
- **REQ-14**: Eliminar cuenta (baja voluntaria).  
- **REQ-15**: Eliminar usuarios (administrador).  
- **REQ-16**: Login email/contraseña.  

**ÉPICA-04: Contenido audiovisual**  
- **REQ-17**: Reproducir canciones (play/pausa/cambio).  
- **REQ-18**: Búsqueda de canciones.  
- **REQ-19**: Filtros (género, idioma, duración, fecha).  
- **REQ-20**: Ordenación (alfabético, duración, más escuchadas).  
- **REQ-21**: Subir álbumes/singles (artista).  
- **REQ-22**: Editar álbumes/canciones (artista).  

**ÉPICA-05: Merchandising**  
- **REQ-23**: Búsqueda de artículos.  
- **REQ-24**: Ordenación (alfabético, precio).  
- **REQ-25**: Subir artículos (artista).  
- **REQ-26**: Editar artículos (artista).  

**ÉPICA-06: Artistas**  
- **REQ-27**: Búsqueda de artistas.  
- **REQ-28**: Filtros (género, nacionalidad).  
- **REQ-29**: Ordenación (alfabético, seguidores).  

**ÉPICA-07: Exploración y compra**  
- **REQ-30**: Ver info de álbum.  
- **REQ-31**: Ver info de merch.  
- **REQ-32**: Favoritos (álbum).  
- **REQ-33**: Favoritos (merch).  
- **REQ-34**: Compartir álbum.  
- **REQ-35**: Compartir merch.  
- **REQ-36**: Añadir álbum al carrito.  
- **REQ-37**: Añadir merch al carrito.  
- **REQ-38**: Eliminar del carrito.  
- **REQ-39**: Total del carrito y pago con PayPal.  

**ÉPICA-08: Perfil del usuario**  
- **REQ-40**: Seguidores, seguidos, compras y favoritos.  

**ÉPICA-09: Recomendaciones**  
- **REQ-41**: Recomendaciones por géneros seleccionados.  

**ÉPICA-10: Comentarios**  
- **REQ-42**: Comentarios (con estrellas) sobre compras.  

**ÉPICA-11: Estadísticas (artista)**  
- **REQ-43**: Escuchas (semana/totales), valoración y ventas.  

### Requisitos no funcionales
- **REQ-44**: Accesibilidad, navegación fluida, contraste correcto.  
- **REQ-45**: Privacidad y seguridad (hash contraseña, control de acceso, formularios protegidos).  
- **REQ-46**: Autenticación segura con **OAuth2**.  
- **REQ-47**: Respuesta < **10 s** en operaciones críticas.

### Restricciones arquitectónicas
- **RESTR-1**: Angular 19 y TypeScript.  
- **RESTR-2**: Navegación con `@angular/router`.  
- **RESTR-3**: Arquitectura de **microservicios**.


### Matriz de trazabilidad

| REQ | Épica | Tipo | Descripción resumida | Depende de |
|------|--------|------|----------------------|-------------|
| REQ-01 | ÉPICA-01 | F | Acceso a la página de canciones desde el menú superior | — |
| REQ-02 | ÉPICA-01 | F | Acceso a la página de artistas desde el menú superior | — |
| REQ-03 | ÉPICA-01 | F | Acceso a la página de perfil desde el menú superior | REQ-09, REQ-16 |
| REQ-04 | ÉPICA-01 | F | Acceso a la página de merchandising desde el menú superior | — |
| REQ-05 | ÉPICA-01 | F | Acceso a la página de carrito desde el menú superior | REQ-09, REQ-16 |
| REQ-06 | ÉPICA-02 | F | Enlaces a redes sociales desde el pie de página | — |
| REQ-07 | ÉPICA-02 | F | Enlaces a secciones corporativas desde el pie de página | — |
| REQ-08 | ÉPICA-02 | F | Botón “Back to top” en el pie de página | — |
| REQ-09 | ÉPICA-03 | F | Registro de usuario como Artista u Oyente | — |
| REQ-10 | ÉPICA-03 | F | Creación de usuarios por administrador | REQ-09, REQ-16 |
| REQ-11 | ÉPICA-03 | F | Visualización de lista de usuarios y roles | REQ-09, REQ-16 |
| REQ-12 | ÉPICA-03 | F | Visualización del perfil propio | REQ-09, REQ-16 |
| REQ-13 | ÉPICA-03 | F | Actualización de datos de perfil | REQ-09, REQ-16 |
| REQ-14 | ÉPICA-03 | F | Eliminación voluntaria de cuenta | REQ-09, REQ-16 |
| REQ-15 | ÉPICA-03 | F | Eliminación de usuarios (administrador) | REQ-11 |
| REQ-16 | ÉPICA-03 | F | Inicio de sesión con email y contraseña | REQ-09 |
| REQ-17 | ÉPICA-04 | F | Reproducción de canciones (play, pausa, cambio) | REQ-09 |
| REQ-18 | ÉPICA-04 | F | Búsqueda de canciones | REQ-01 |
| REQ-19 | ÉPICA-04 | F | Filtros de canciones por género, idioma, duración o fecha | REQ-01 |
| REQ-20 | ÉPICA-04 | F | Ordenación de canciones (alfabético, duración, más escuchadas) | REQ-01 |
| REQ-21 | ÉPICA-04 | F | Subida de álbumes y/o singles por artistas | REQ-09 |
| REQ-22 | ÉPICA-04 | F | Modificación de datos de canciones/álbumes | REQ-09, REQ-21 |
| REQ-23 | ÉPICA-05 | F | Búsqueda de artículos de merchandising | REQ-04 |
| REQ-24 | ÉPICA-05 | F | Ordenación de artículos (alfabético o precio) | REQ-04 |
| REQ-25 | ÉPICA-05 | F | Subida de artículos de merchandising por artistas | REQ-09 |
| REQ-26 | ÉPICA-05 | F | Modificación de artículos de merchandising | REQ-09, REQ-25 |
| REQ-27 | ÉPICA-06 | F | Búsqueda de artistas | REQ-02 |
| REQ-28 | ÉPICA-06 | F | Filtro de artistas por género o nacionalidad | REQ-02 |
| REQ-29 | ÉPICA-06 | F | Ordenación de artistas (alfabético o seguidores) | REQ-02 |
| REQ-30 | ÉPICA-07 | F | Visualización de información de un álbum | REQ-09, REQ-21 |
| REQ-31 | ÉPICA-07 | F | Visualización de información de un artículo de merchandising | REQ-09, REQ-25 |
| REQ-32 | ÉPICA-07 | F | Añadir álbum a favoritos | REQ-09, REQ-21 |
| REQ-33 | ÉPICA-07 | F | Añadir artículo de merchandising a favoritos | REQ-09, REQ-25 |
| REQ-34 | ÉPICA-07 | F | Compartir álbum | REQ-09, REQ-21 |
| REQ-35 | ÉPICA-07 | F | Compartir artículo de merchandising | REQ-09, REQ-25 |
| REQ-36 | ÉPICA-07 | F | Añadir álbum al carrito | REQ-09, REQ-21 |
| REQ-37 | ÉPICA-07 | F | Añadir artículo al carrito | REQ-09, REQ-25 |
| REQ-38 | ÉPICA-07 | F | Eliminar artículos no deseados del carrito | REQ-05, REQ-09, REQ-21, REQ-25 |
| REQ-39 | ÉPICA-07 | F | Visualizar total del carrito y realizar pago PayPal | REQ-05, REQ-09, REQ-21, REQ-25 |
| REQ-40 | ÉPICA-08 | F | Visualizar seguidores, seguidos, compras y favoritos en el perfil | REQ-03, REQ-09, REQ-12 |
| REQ-41 | ÉPICA-09 | F | Recomendaciones basadas en géneros seleccionados | REQ-09, REQ-12 |
| REQ-42 | ÉPICA-10 | F | Añadir comentarios a artículos/álbumes comprados | REQ-09, REQ-39, REQ-40 |
| REQ-43 | ÉPICA-11 | F | Visualizar estadísticas del artista (escuchas, valoraciones, ventas) | REQ-03, REQ-17, REQ-39, REQ-42 |
| REQ-44 | — | NF | Accesibilidad, navegación fluida y diseño consistente | — |
| REQ-45 | — | NF | Privacidad y seguridad de los datos del usuario | — |
| REQ-46 | — | NF | Autenticación mediante protocolo estándar (OAuth2) | — |
| REQ-47 | — | NF | Tiempo de respuesta inferior a 10 segundos | — |
| RESTR-1 | — | REST | Implementación con Angular 19 y TypeScript | — |
| RESTR-2 | — | REST | Gestión de navegación con @angular/router | — |
| RESTR-3 | — | REST | Arquitectura basada en microservicios | — |

<img width="963" height="584" alt="imagenGPS1" src="https://github.com/user-attachments/assets/c33f0f17-6297-42d8-b58b-c67f99e1b995" />

#### Análisis de dependencias

Se puede visualizar que la cantidad de requisitos que dependen de cada uno es la siguiente:

- **REQ-09:** 25 requisitos  
- **REQ-21:** 7 requisitos  
- **REQ-25:** 7 requisitos  
- **REQ-16:** 6 requisitos  
- **REQ-01:** 3 requisitos  
- **REQ-02:** 3 requisitos  
- **REQ-04:** 2 requisitos  
- **REQ-05:** 2 requisitos  
- **REQ-03:** 2 requisitos  
- **REQ-12:** 2 requisitos  
- **REQ-39:** 2 requisitos  
- **REQ-11:** 1 requisito  
- **REQ-40:** 1 requisito  
- **REQ-17:** 1 requisito  
- **REQ-42:** 1 requisito  

Esto permitirá **determinar la prioridad de implementación** y establecer un **orden lógico de desarrollo**, enfocando los esfuerzos iniciales en los requisitos con mayor número de dependencias.


## Cálculo del esfuerzo del equipo
| Integrante | Horas/día | Otros proyectos (h) | Tiempo personal (h) | Actividades SCRUM (h) | Horas esfuerzo disponible |
|---|---|---|---|---|---|
| Lucas | 8 | 4 | 1 | 1 | 2 |
| Javier | 8 | 4 | 0.75 | 1 | 2.25 |
| Enrique | 8 | 4 | 0.75 | 1 | 2.25 |
| Jorge | 8 | 3 | 0.5 | 2 | 2.5 |
| **Total/día** | | | | | **9 h** |
| **Total/Sprint** | | | | | **45 h** |

## Priorización de los requisitos (MoSCoW)
En la siguiente tabla, clasificamos los diferentes requisitos que hemos recopilado según su relevancia. Para ello, seguimos el modelo **MoSCoW** (Must, Should, Could, Won’t), siendo *Must* los más prioritarios y *Won’t* los prescindibles.

Cada miembro del equipo asigna M (Must), S (Should), C (Could) o W (Won’t) a cada requisito para definir entre todos su priorización.


| REQ | Lucas | Javier | Enrique | Jorge | Media |
|------|--------|---------|----------|--------|--------|
| REQ-01 | M | M | M | M | M |
| REQ-02 | M | M | M | M | M |
| REQ-03 | M | M | M | M | M |
| REQ-04 | M | M | M | M | M |
| REQ-05 | M | M | M | M | M |
| REQ-06 | C | S | S | S | S |
| REQ-07 | C | S | S | S | S |
| REQ-08 | S | S | S | S | S |
| REQ-09 | M | M | M | M | M |
| REQ-10 | M | M | M | M | M |
| REQ-11 | M | M | M | M | M |
| REQ-12 | M | M | M | M | M |
| REQ-13 | M | S | S | S | S |
| REQ-14 | M | S | S | S | S |
| REQ-15 | M | M | M | M | M |
| REQ-16 | M | M | M | M | M |
| REQ-17 | M | M | M | M | M |
| REQ-18 | M | M | M | S | M |
| REQ-19 | S | M | M | S | M |
| REQ-20 | S | M | M | S | M |
| REQ-21 | M | M | M | M | M |
| REQ-22 | M | S | S | S | S |
| REQ-23 | M | M | M | M | M |
| REQ-24 | S | S | S | S | S |
| REQ-25 | M | M | M | M | M |
| REQ-26 | M | S | S | S | S |
| REQ-27 | M | M | M | S | M |
| REQ-28 | S | S | S | S | S |
| REQ-29 | S | S | S | S | S |
| REQ-30 | M | M | M | M | M |
| REQ-31 | M | M | M | M | M |
| REQ-32 | S | S | S | S | S |
| REQ-33 | S | S | S | S | S |
| REQ-34 | S | C | C | S | C |
| REQ-35 | S | C | C | S | C |
| REQ-36 | M | M | M | M | M |
| REQ-37 | M | M | M | M | M |
| REQ-38 | M | M | M | M | M |
| REQ-39 | M | M | M | M | M |
| REQ-40 | M | S | M | S | S |
| REQ-41 | S | C | C | C | C |
| REQ-42 | M | M | M | M | M |
| REQ-43 | C | C | C | C | C |
| REQ-44 | M | M | C | S | M |
| REQ-45 | M | S | M | S | S |
| REQ-46 | M | S | M | M | M |
| REQ-47 | S | S | M | S | S |

**Leyenda:**  
- **M (Must):** Imprescindible  
- **S (Should):** Importante  
- **C (Could):** Deseable  
- **W (Won’t):** Prescindible o fuera de alcance  

La priorización obtenida refleja que los requisitos más críticos (Must) se centran en la autenticación, la navegación, la gestión de usuarios, el contenido principal y las operaciones de compra, lo cual alinea el desarrollo con los objetivos fundamentales del proyecto.

## Estimación de los requisitos
La media se ha realizado aproximando a valores con granularidad de 0.5h, para facilitar luego el cálculo total de horas.  

(Coloca aquí la tabla completa de estimación de horas de los requisitos, desde REQ-01 hasta REQ-47, con sus medias y total de 136 horas.)
### Estimación de los requisitos

La media se ha realizado aproximando a valores con granularidad de 0.5h, para facilitar luego el cálculo total de horas.

| REQ | Lucas | Javier | Enrique | Jorge | Media (h) |
|------|--------|---------|----------|--------|------------|
| REQ-01 | 1 | 1.5 | 1 | 1 | 1 |
| REQ-02 | 1 | 1 | 1 | 1 | 1 |
| REQ-03 | 1 | 1 | 1 | 1 | 1 |
| REQ-04 | 1 | 1 | 1 | 1 | 1 |
| REQ-05 | 1 | 1 | 1 | 1 | 1 |
| REQ-06 | 1 | 1 | 1.5 | 2 | 1 |
| REQ-07 | 1 | 1 | 1.5 | 2 | 1 |
| REQ-08 | 1 | 1 | 1 | 1 | 1 |
| REQ-09 | 8 | 6 | 10 | 6 | 8 |
| REQ-10 | 6 | 8 | 6 | 6 | 6 |
| REQ-11 | 3 | 3 | 4 | 4 | 4 |
| REQ-12 | 2 | 1.5 | 2 | 2 | 2 |
| REQ-13 | 2 | 2 | 3 | 2 | 2 |
| REQ-14 | 2 | 1.5 | 2 | 2 | 2 |
| REQ-15 | 2 | 2 | 2 | 2 | 2 |
| REQ-16 | 4 | 2 | 4 | 2 | 3 |
| REQ-17 | 2 | 2 | 2 | 2 | 2 |
| REQ-18 | 2 | 3 | 2 | 2 | 2 |
| REQ-19 | 1 | 2 | 3 | 3 | 2 |
| REQ-20 | 1 | 1 | 2 | 2 | 2 |
| REQ-21 | 6 | 4 | 6 | 4 | 5 |
| REQ-22 | 4 | 4 | 4 | 4 | 4 |
| REQ-23 | 2 | 2 | 3 | 2 | 2 |
| REQ-24 | 2 | 2 | 2 | 3 | 2 |
| REQ-25 | 6 | 4 | 5 | 4 | 5 |
| REQ-26 | 4 | 3 | 4 | 3 | 4 |
| REQ-27 | 2 | 2 | 2 | 2 | 2 |
| REQ-28 | 1 | 2 | 2 | 2 | 2 |
| REQ-29 | 2 | 2 | 2 | 2 | 2 |
| REQ-30 | 2 | 2 | 2 | 2 | 2 |
| REQ-31 | 2 | 2 | 2 | 2 | 2 |
| REQ-32 | 2 | 2 | 2 | 2 | 2 |
| REQ-33 | 2 | 2 | 2 | 2 | 2 |
| REQ-34 | 1 | 1 | 1 | 1 | 1 |
| REQ-35 | 1 | 1 | 1 | 1 | 1 |
| REQ-36 | 1 | 1 | 1 | 1 | 1 |
| REQ-37 | 1 | 1 | 1 | 1 | 1 |
| REQ-38 | 1 | 1 | 1 | 1 | 1 |
| REQ-39 | 4 | 4 | 4 | 2 | 4 |
| REQ-40 | 6 | 3 | 6 | 4 | 5 |
| REQ-41 | 2 | 2 | 1 | 2 | 2 |
| REQ-42 | 4 | 2 | 4 | 4 | 4 |
| REQ-43 | 4 | 6 | 6 | 4 | 5 |
| REQ-44 | 10 | 8 | 12 | 10 | 10 |
| REQ-45 | 10 | 10 | 12 | 8 | 10 |
| REQ-46 | 6 | 4 | 6 | 4 | 6 |
| REQ-47 | 4 | 4 | 4 | 4 | 4 |

**Total estimado:** 136 horas  

## Estimación del proyecto
El proyecto tiene una duración estimada de **136 horas** distribuidas en **3 sprints** de **45 horas cada uno**, completando la planificación total del desarrollo.

## Definición de la planificación, adaptada al proceso de desarrollo a seguir
Nuestro proyecto, siguiendo con la metodología SCRUM, se dividirá en un total de 3 iteraciones o sprints, los cuáles tendrán una duración de 1 semana y a los que se dedicarán unas 45 horas a cada uno aproximadamente, para que cuadre con la duración estimada del proyecto (136 horas).

Durante la ejecución de cada sprint, el equipo desarrollará las funcionalidades de cada UH asociada a ese sprint. Cada miembro realizará actualizaciones periódicas al resto del equipo por los medios especificados en el Team Charter.
Al final de cada sprint, el equipo realizará un sprint retrospective para identificar dificultades encontradas y posibles puntos de mejora, con el objetivo de solventar posibles problemas de cara al siguiente sprint.

## Cálculo del coste del proyecto
| Rol | Nombre | Coste/hora | Horas/sprint | Coste/sprint | Coste total |
|---|---|---|---|---|---|
| Desarrollador | Lucas | 20€ | 10 | 200€ | 600€ |
| Desarrollador | Javier | 20€ | 11.25 | 225€ | 675€ |
| Desarrollador | Enrique | 20€ | 11.25 | 225€ | 675€ |
| Desarrollador | Jorge | 20€ | 12.5 | 250€ | 750€ |

El coste por hora está calculado según un salario medio de programador junior (20.000€ anuales, con un coste por hora para la empresa de unos 20€).  
**Coste total del proyecto: 2.700€**

## Viabilidad por rol y general
El total de horas del proyecto asciende a **136 horas**.  
Las horas disponibles por sprint son **45**.  

Cálculo de viabilidad general:  
(136 / (45 * 3)) * 100 = **100,74%**

Previniendo márgenes de tiempo generosos para el desarrollo, la **viabilidad general ronda el 100%**, dando una previsión viable que evita tanto la infrautilización como la sobrecarga del equipo.

La **viabilidad por rol** no se ha contemplado de momento, al no estar divididas las tareas para cada desarrollador.

## Gestión del tiempo
Para la gestión del tiempo, se ha utilizado **ProjectLibre** para realizar una planificación por cada Sprint, y otra por cada Épica.

### Planificación por épicas

<img src="https://github.com/user-attachments/assets/f3392deb-02fa-430f-a6f9-5751765b357b" alt="imagenGPS5" style="max-width:1000px; height:auto;" />

### Planificación por sprints
- **Sprint 1:**  

<img src="https://github.com/user-attachments/assets/c0b04a36-0619-4530-ba57-de5dbefffe0a" alt="imagenGPS2" style="max-width:1000px; height:auto;" />

- **Sprint 2:**  

<img src="https://github.com/user-attachments/assets/a3b8a906-5821-419b-be29-af8ed4272376" alt="imagenGPS3" style="max-width:1500px; height:auto;" />

- **Sprint 3:**  

<img src="https://github.com/user-attachments/assets/4c9d92db-0e95-43be-8eb2-3bc119b06531" alt="imagenGPS4" style="max-width:1000px; height:auto;" />
