# Ejercicio de Integración con GitHub

## Instrucciones

---

### 1. Clonar el repositorio

1. Clona el repositorio remoto en tu equipo.
2. Accede a la carpeta del proyecto.
3. Crea una rama con tu primer nombre y apellido (por ejemplo: `juan-perez`) y muévete a ella.

---

### 2. Creación de archivos y primer commit

1. Crea un archivo con tu nombre (por ejemplo: `juan-perez.txt`) y escribe dentro tu **nombre completo** y tu **rol/área**.
2. Crea un segundo archivo llamado `password.txt` y escribe cualquier texto dentro simulando una contraseña.
3. Crea el archivo `.gitignore` y configúralo para que `password.txt` no sea rastreado por Git.
4. Envía `.gitignore` y el archivo con tu nombre a la *Staging Area* (puedes usar `git add .`).
5. Realiza un commit con un mensaje descriptivo.

---

### 3. Merge y resolución de conflictos

1. Estando en tu rama personal, crea una nueva rama llamada `ajuste-estado` y muévete a ella.
2. Abre el archivo `proyecto.txt` y modifica la línea existente para que diga:

   > `Estado del proyecto: En revisión`

3. Guarda el archivo y realiza un commit con un mensaje descriptivo.
4. Regresa a tu rama personal.
5. Abre nuevamente `proyecto.txt` y modifica la misma línea para que ahora diga:

   > `Estado del proyecto: Completado por <Tu nombre>`

6. Guarda el archivo y realiza un commit con un mensaje descriptivo.
7. Genera un merge entre tu rama personal y la rama `ajuste-estado`.
8. Resuelve el conflicto presentado quedándote con alguna de las dos opciones.
9. Agrega el archivo `proyecto.txt` a la *Staging Area*.
10. Realiza un commit para cerrar el merge.
11. Elimina la rama `ajuste-estado`.

---

### 4. Compartir con el repositorio remoto

1. Finalmente, sube tu rama personal al repositorio remoto.
