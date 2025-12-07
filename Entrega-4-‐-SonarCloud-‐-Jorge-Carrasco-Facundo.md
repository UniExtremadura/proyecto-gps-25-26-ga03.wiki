# Introducción

Este cuarto trabajo práctico tiene como objetivo analizar la calidad del código usando SonarCloud, identificar problemas de mantenibilidad, corregirlos siguiendo el proceso de desarrollo de la asignatura y mostrar la evolución del estado del proyecto entre el análisis inicial y el final.

El proyecto analizado es un fork individual del servicio Estadísticas.

# Repositorios

Enlace a SonarCloud: https://sonarcloud.io/summary/new_code?id=JorgeCarrascoF_undersounds_GPS2025_GA03_estadisticas&branch=main

Enlace al repositorio: https://github.com/JorgeCarrascoF/undersounds_GPS2025_GA03_estadisticas

# Análisis inicial

El análisis inicial de SonarCloud reveló 144 incidencias:

![SonarCloudInicial](https://github.com/user-attachments/assets/e90c79c9-1fb7-4045-8c66-89b20dd38d34)

La mayoría de las incidencias correspondían a code smells, principalmente por importar librerías sin utilizar u obsoletas.
Una pequeña parte de las incidencias eran de seguridad, provocadas por utilizar parámetros proporcionados por el usuario sin sanear para eliminar el contenido malicioso.

# Análisis final

Se han logrado arreglar 130 incidencias. Se mantienen otras 28 (incluyendo algunas nuevas respecto al análisis inicial) asociadas a librerías obsoletas generadas por Swagger Generator, así que se han mantenido para evitar problemas de compilación. Aun así, no se han marcado como Aceptadas, para tratarlas en un futuro:

![SonarCloudFinal](https://github.com/user-attachments/assets/1f550e8d-5d24-4625-ac7f-feb7d8756d0b)

La gran cantidad de incidencias resueltas hacía impráctico resolver cada una en un commit independiente, por lo que se ha optado por usar cada commit para resolver incidencias similares (bajo previa consulta al profesor).

# Conclusiones 

Gracias a SonarCloud se consiguieron resolver incidencias que causarían una potencial deuda técnica en el proyecto a futuro, mejorando la mantenibilidad del código.
