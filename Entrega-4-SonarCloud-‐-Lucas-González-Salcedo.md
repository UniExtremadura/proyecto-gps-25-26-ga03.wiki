# Trabajo Práctico 4 – Evaluación de Calidad con SonarCloud
# Gestión de Proyectos Software
Nombre: Lucas González Salcedo

# 1. Introducción
Este cuarto trabajo práctico tiene como objetivo analizar la calidad del código usando SonarCloud, identificar problemas de mantenibilidad y corregirlos siguiendo el proceso de desarrollo de la asignatura. El proyecto analizado es un fork individual del componente Frontend.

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
Severidad: Minor
Tipo: Code Smell (Maintainability)

Código Original
<img width="877" height="189" alt="Captura de pantalla 2025-12-07 013233" src="https://github.com/user-attachments/assets/03587f80-c847-4790-8b5a-5d738df053d4" />

Código Corregido
<img width="952" height="195" alt="Captura de pantalla 2025-12-07 013249" src="https://github.com/user-attachments/assets/fe6b998f-f163-46ed-abdf-1fbf3de2916b" />

Cambios Realizados
Se cambió el tipo del parseFloat a Number para que no haga la conversión global.
Commit

<img width="1250" height="50" alt="Captura de pantalla 2025-12-07 013908" src="https://github.com/user-attachments/assets/408cf396-6763-4639-874b-b78b9bcc0be8" />

### Issue #2: 
Severidad: Minor
Tipo: Code Smell (Maintainability)

Código Original:
<img width="843" height="35" alt="Captura de pantalla 2025-12-07 015723" src="https://github.com/user-attachments/assets/a5130215-f302-4b7e-b95c-cfe12a998728" />
Código corregido:
<img width="831" height="28" alt="Captura de pantalla 2025-12-07 015646" src="https://github.com/user-attachments/assets/cc9cc627-eaf3-4cd8-b01c-2ed487d2e1c6" />


Commit
<img width="1255" height="45" alt="Captura de pantalla 2025-12-07 014843" src="https://github.com/user-attachments/assets/e4864ac9-be1d-4c36-a47f-819b1850fb5f" />

### Issue #3:
### Severidad: Minor
### Tipo: Code Smell 
Solución aplicada:
Se eliminaron los tres imports que no se estaban utlizando para nada.
### Código original:
<img width="701" height="138" alt="Captura de pantalla 2025-12-07 232827" src="https://github.com/user-attachments/assets/b516d70e-2c1f-45ca-bfee-0ea63d44ddfe" />

### Código corregido:
<img width="690" height="93" alt="Captura de pantalla 2025-12-07 232919" src="https://github.com/user-attachments/assets/cd6e610f-7d30-476f-a836-37567d26f713" />

# 4. Evolución del Proyecto en SonarCloud
Tras aplicar todas las correcciones, se realizó un nuevo análisis en SonarCloud. En el apartado Activity del proyecto puede verse la considerable disminución del número total de issues y la mejora general de la calidad del código.
<img width="804" height="728" alt="Captura de pantalla 2025-12-07 234637" src="https://github.com/user-attachments/assets/6d6e961c-8557-40de-b9ff-039515d5de8f" />


# 5. Conclusiones
El análisis en SonarCloud ha permitido detectar y corregir tanto errores funcionales como problemas de calidad interna del código.
El resultado final es un proyecto con una calidad mejorada y una deuda técnica reducida.