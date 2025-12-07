# Trabajo Práctico 4 – Evaluación de Calidad con SonarCloud
**Gestión de Proyectos Software**  
**Nombre:** Enrique Márquez García  

---

## 1. Introducción

Este cuarto trabajo práctico tiene como objetivo analizar la calidad del código usando SonarCloud, identificar problemas de mantenibilidad, corregirlos siguiendo el proceso de desarrollo de la asignatura y mostrar la evolución del estado del proyecto entre el análisis inicial y el final.

El proyecto analizado es un fork individual del componente **Usuarios y Autorización**.

---

## 2. Repositorios

- **Repositorio GitHub (fork):**  
  https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion

- **Proyecto SonarCloud:**  
  https://sonarcloud.io/project/overview?id=EnriqueSCJ_undersounds_GPS2025_GA03_usuarios_y_autorizacion

---

## 3. Primer Análisis en SonarCloud

El proyecto fue conectado a SonarCloud mediante GitHub Actions y se realizó un primer análisis sin aplicar cambios. Este análisis detectó un total de **132 issues**, distribuidas entre severidades *Blocker*, *Critical*, *Major* y *Minor*.

Este análisis sirve como referencia para evaluar la mejora tras aplicar correcciones.

---

# Issues Resueltas – SonarCloud

Documentación de las issues detectadas por SonarCloud y su resolución.

Durante el proceso de corrección, las primeras modificaciones provocaron la aparición de **tres nuevas issues adicionales**, derivadas principalmente de inconsistencias de nomenclatura generadas por los cambios iniciales. Estas incidencias también fueron resueltas y pueden observarse en la siguiente captura:

<img width="1112" height="347" alt="image" src="https://github.com/user-attachments/assets/4508e3d2-0fb4-4ff6-b3ec-21989938cacc" />

Cada una de las issues corregidas —incluyendo tanto las iniciales como las derivadas— se resolvió mediante un **commit independiente**, siguiendo el proceso indicado en la asignatura y permitiendo trazar de forma clara la evolución del proyecto.

---

## Issue #1: Provide a value for field "userId"

**Archivo:** `swagger_server/test/test_me_controller.py`  
**Severidad:** Blocker  
**Tipo:** Pitfall (Reliability)  

### Descripción del Problema
En el método `test_me_follows_user_id_delete`, el parámetro del formato de string no coincidía con el placeholder en la URL. La URL usaba `{userId}` pero el `.format()` intentaba pasarle `user_id`.

### Código Original
```python
response = self.client.open(
    '/universidadpolitcnic-44f/Usuarios_y_autorizacion/1.0.0/me/follows/{userId}'.format(user_id='user_id_example'),
    method='DELETE')
```

### Código Corregido
```python
response = self.client.open(
    '/universidadpolitcnic-44f/Usuarios_y_autorizacion/1.0.0/me/follows/{userId}'.format(userId='user_id_example'),
    method='DELETE')
```

### Cambios Realizados
- Se cambió el parámetro `user_id` por `userId` en `.format()` para que coincida con el placeholder de la URL.

### Commit
```
551a19c - fix: corregir parámetro userId en test_me_follows_user_id_delete
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/551a19c

---

## Issue #2: Cognitive Complexity demasiado alta en artists_get

**Archivo:** `swagger_server/controllers/artists_controller.py`  
**Severidad:** Critical  
**Tipo:** Code Smell (Maintainability)  
**Complejidad Cognitiva:** 22 → 15 (reducida)  

### Descripción del Problema
La función `artists_get` tenía una complejidad cognitiva de 22, superando el límite permitido de 15. Esto dificulta la lectura, mantenimiento y testing del código.

### Solución Aplicada
Se refactorizó la función extrayendo lógica en 4 funciones auxiliares privadas:

1. `_parse_pagination(page, page_size)`
2. `_build_filters(q, user_id, userId)`
3. `_get_order_clause(sort_by, sortBy, sort_order, sortOrder)`
4. `_serialize_user(user)`

### Mejoras Implementadas
- Reducción de complejidad cognitiva de 22 a ~10  
- Mejor separación de responsabilidades  
- Código más testeable  
- Mayor legibilidad y mantenibilidad  
- Uso de diccionario para mapeo de columnas de ordenación  
- List comprehension en lugar de bucle for manual  

### Código Refactorizado
```python
def artists_get(page=None, page_size=None, q=None, sort_by=None, sort_order=None, 
                sortBy=None, sortOrder=None, user_id=None, userId=None, token_info=None):
    session = get_session()
    try:
        page_value, page_size_value = _parse_pagination(page, page_size)
        
        filters, error = _build_filters(q, user_id, userId)
        if error:
            return error

        order_clause, sort_by_normalized, sort_order_normalized = _get_order_clause(
            sort_by, sortBy, sort_order, sortOrder
        )

        # ... resto de la lógica simplificada
        items = [_serialize_user(user) for user in rows]
        # ...
```

### Commit
```
46757b7 - refactor: reducir complejidad cognitiva de artists_get de 22 a 15
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/46757b7 

---

## Issue #3: Convención de nombres para función check_bearerAuth

**Archivos:**  
- `swagger_server/controllers/authorization_controller.py`  
- `swagger_server/swagger/swagger.yaml`

**Severidad:** Major  
**Tipo:** Code Smell (Maintainability)  

### Descripción del Problema
La función no cumplía con la convención de nombres `snake_case`.

### Solución Aplicada
Se renombró:

- `check_bearerAuth` → `check_bearer_auth`

### Commit
```
1efc7f8 - refactor: renombrar check_bearerAuth a check_bearer_auth
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/1efc7f8 

---

## Issue #4: Convención de nombres para función CORS

**Archivo:** `swagger_server/__main__.py`  
**Severidad:** Major  

### Descripción del Problema
La función `CORS` usaba mayúsculas, incumpliendo la convención de funciones Python.

### Solución Aplicada
Se renombró:

- `CORS` → `cors`

y se actualizaron:

- import  
- definición  
- llamadas  

### Commit
```
bb12dfb - refactor: renombrar CORS a cors para cumplir convención de nombres
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/bb12dfb 

---

## Issue #5: Convención de nombres para parámetro userId

**Archivo:** `swagger_server/controllers/artists_controller.py`  
**Función:** `_build_filters`  
**Severidad:** Minor  

### Solución Aplicada
`userId` → `user_id_param`

### Commit
```
14919e7 - refactor: renombrar parámetro userId a user_id_param en _build_filters
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/14919e7 

---

## Issue #6: Convención de nombres para parámetro sortBy

**Archivo:** `swagger_server/controllers/artists_controller.py`  
**Función:** `_get_order_clause`  
**Severidad:** Minor  

### Solución Aplicada
`sortBy` → `sort_by_param`

### Commit
```
64eeef9 - refactor: renombrar parámetro sortBy a sort_by_param en _get_order_clause
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/64eeef9 

---

## Issue #7: Convención de nombres para parámetro sortOrder

**Archivo:** `swagger_server/controllers/artists_controller.py`  
**Función:** `_get_order_clause`  
**Severidad:** Minor  

### Solución Aplicada
`sortOrder` → `sort_order_param`

### Commit
```
2599c8f - refactor: renombrar parámetro sortOrder a sort_order_param en _get_order_clause
```

### Enlace al commit:
https://github.com/EnriqueSCJ/undersounds_GPS2025_GA03_usuarios_y_autorizacion/commit/2599c8f 

---

## 4. Evolución del Proyecto en SonarCloud

Tras aplicar todas las correcciones, se realizó un nuevo análisis en SonarCloud. En el apartado **Activity** del proyecto puede verse la disminución del número total de issues y la mejora general de la calidad del código.

<img width="677" height="623" alt="image" src="https://github.com/user-attachments/assets/b6865ce6-9e78-4019-877f-478067e1a0c9" />

---

## 5. Conclusiones

El uso de SonarCloud ha permitido detectar y corregir tanto errores funcionales como problemas de calidad interna del código.  
A lo largo de esta práctica se consiguió:

- Reducir complejidad cognitiva en funciones clave.  
- Alinear el proyecto con las convenciones de Python.  
- Corregir errores en tests.  
- Mejorar la mantenibilidad y claridad del código.  
- Resolver issues nuevas generadas automáticamente al corregir las primeras.

El resultado final es un proyecto con una calidad mejorada y una deuda técnica reducida.

