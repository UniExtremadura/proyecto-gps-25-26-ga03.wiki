# Trabajo Práctico 4 – Evaluación de Calidad con SonarCloud
# Gestión de Proyectos Software
Nombre: Lucas González Salcedo

# 1. Introducción
Esta práctica se centra en la evaluación de la calidad del código mediante la integración de SonarCloud en nuestro proeycto. El objetivo principal es detectar incidencias relacionadas con mantenibilidad, estilo y posibles errores, aplicar las correcciones siguiendo las pautas de la asignatura y documentar la evolución del proceso. El proyecto analizado corresponde a un fork del componente Frontend, sobre el cual se realizaron los análisis iniciales y posteriores tras las modificaciones.

# 2. Repositorios
Repositorio GitHub del fork:
https://github.com/LucasGl19/undersounds_GPS2025_GA03_frontend.git

Proyecto en SonarCloud:
https://sonarcloud.io/project/overview?id=LucasGl19_undersounds_GPS2025_GA03_frontend

# 3. Primer Análisis en SonarCloud
El proyecto fue conectado a SonarCloud mediante GitHub Actions y se realizó un primer análisis sin aplicar cambios. Este análisis detectó un total de 277 issues.
<img width="806" height="717" alt="Captura de pantalla 2025-12-07 231651" src="https://github.com/user-attachments/assets/1199cb53-57a1-4919-b928-fb2bc4beb7d6" />


## Documentación de las issues detectadas por SonarCloud y su resolución.

Cada una de las issues corregidas se resolvió haciendo un commit independiente, siguiendo el proceso indicado en la asignatura y permitiendo trazar de forma clara la evolución del proyecto.

### Issue #1: 
* Severidad: Minor
* Tipo: Code Smell (Maintainability)
* Solución aplicada: se cambió el tipo del parseFloat a Number para que no haga la conversión global.

* Código Original
<img width="877" height="189" alt="Captura de pantalla 2025-12-07 013233" src="https://github.com/user-attachments/assets/03587f80-c847-4790-8b5a-5d738df053d4" />

* Código Corregido
<img width="952" height="195" alt="Captura de pantalla 2025-12-07 013249" src="https://github.com/user-attachments/assets/fe6b998f-f163-46ed-abdf-1fbf3de2916b" />

* Commit

<img width="1250" height="50" alt="Captura de pantalla 2025-12-07 013908" src="https://github.com/user-attachments/assets/408cf396-6763-4639-874b-b78b9bcc0be8" />

### Issue #2: 
* Severidad: Minor
* Tipo: Code Smell (Maintainability)
* Solución aplicada: se utilizó la expresión "Boolean" en la función de filtrado para evitar redundancia.

* Código Original:
<img width="843" height="35" alt="Captura de pantalla 2025-12-07 015723" src="https://github.com/user-attachments/assets/a5130215-f302-4b7e-b95c-cfe12a998728" />
* Código corregido:
<img width="831" height="28" alt="Captura de pantalla 2025-12-07 015646" src="https://github.com/user-attachments/assets/cc9cc627-eaf3-4cd8-b01c-2ed487d2e1c6" />

* Commit
<img width="1255" height="45" alt="Captura de pantalla 2025-12-07 014843" src="https://github.com/user-attachments/assets/e4864ac9-be1d-4c36-a47f-819b1850fb5f" />

### Issue #3:
* Severidad: Minor
* Tipo: Code Smell 
* Solución aplicada: se eliminaron los tres imports que no se estaban utlizando para nada. Por tanto, se resolvieron 3 incidencias del mismo tipo en el mismo archivo.

* Código original:
<img width="701" height="138" alt="Captura de pantalla 2025-12-07 232827" src="https://github.com/user-attachments/assets/b516d70e-2c1f-45ca-bfee-0ea63d44ddfe" />

* Código corregido:
<img width="690" height="93" alt="Captura de pantalla 2025-12-07 232919" src="https://github.com/user-attachments/assets/cd6e610f-7d30-476f-a836-37567d26f713" />

* Commit:

<img width="1253" height="70" alt="Captura de pantalla 2025-12-07 233010" src="https://github.com/user-attachments/assets/eed3703f-c364-4fa8-92b0-550ae09c0906" />

### Issue #4:
* Severidad: Major
* Tipo: Bug
* Solución aplicada: se eliminó la duplicación de la propiedad en el archivo .css

* Código original:

<img width="352" height="294" alt="Captura de pantalla 2025-12-07 022707" src="https://github.com/user-attachments/assets/e403e903-9a37-4878-be5f-d64c291d3642" />

* Código corregido:

<img width="328" height="277" alt="Captura de pantalla 2025-12-07 022715" src="https://github.com/user-attachments/assets/6400d7b6-d6d1-4f30-93be-5bed234bca49" />

* Commit:

<img width="1247" height="71" alt="image" src="https://github.com/user-attachments/assets/720cb2aa-5dd1-4fcf-ae95-5ec385ae2d79" />

### Issue #5:
* Severidad: Major
* Tipo: Code Smell
* Solución aplicada: se definieron los servicios inyectados en el constructor como readonly (los hace invariables)

* Código original:

<img width="670" height="34" alt="Captura de pantalla 2025-12-07 234037" src="https://github.com/user-attachments/assets/d0c5d4fc-d491-4724-95b4-df293fa1c537" />


* Código corregido:

<img width="851" height="33" alt="Captura de pantalla 2025-12-07 234028" src="https://github.com/user-attachments/assets/1d37fd47-db25-4dbf-9214-ff581800ed60" />

* Commit:

<img width="1246" height="70" alt="image" src="https://github.com/user-attachments/assets/1f8f8d59-5ce1-4699-84a1-3aa399826378" />

# 4. Evolución del Proyecto en SonarCloud
Una vez realizadas las correcciones, se ejecutaron nuevos análisis en SonarCloud que reflejaron una mejora en los indicadores de calidad. El número de issues y la deuda técnica se redujeron de forma notable.

La evolución puede observarse en el historial del proyecto dentro del apartado Activity, donde se aprecia cómo cada commit asociado a una corrección contribuyó a disminuir progresivamente las incidencias. Además de la reducción cuantitativa, se logró una mayor consistencia en la base de código, con funciones más simples, dependencias inyectadas correctamente definidas y eliminación de redundancias. En conjunto, el proyecto pasó de un estado inicial con múltiples advertencias a una versión más estable y alineada con las buenas prácticas de desarrollo. En la imagen siguiente puede verse como el número de issues disminuyó:

<img width="804" height="728" alt="Captura de pantalla 2025-12-07 234637" src="https://github.com/user-attachments/assets/6d6e961c-8557-40de-b9ff-039515d5de8f" />


# 5. Conclusiones

El uso de SonarCloud ha sido clave para identificar problemas de calidad interna y guiar la corrección de los mismos. Entre los logros más relevantes de esta práctica se encuentran:

* Corrección de convenciones de nombres y parámetros para mejorar la legibilidad.

* Eliminación de advertencias de TypeScript mediante el uso de readonly en servicios inyectados.

* Configuración adecuada del pipeline para que SonarCloud registre la cobertura de tests.

* Disminución del número total de issues del proyecto.

En conclusión, el proyecto alcanzó un estado de mayor mantenibilidad y claridad, cumpliendo con los objetivos de la asignatura y demostrando la utilidad de integrar herramientas de análisis de código con el flujo de trabajo.