# Gradebook App - FreeCodeCamp Mini Project

Este proyecto es un **mini proyecto de FreeCodeCamp** dentro del curso *JavaScript Algorithms and Data Structures*.  
El objetivo principal es **repasar fundamentos de JavaScript** construyendo una aplicación que calcula el promedio de la clase, determina la calificación de un estudiante y genera un mensaje indicando si pasó o falló el curso.

---

## 🔹 Funcionalidades

1. **Calcular el promedio de la clase**
   - Se utiliza un **bucle `for...of`** para sumar todos los puntajes de los estudiantes.
   - La función `getAverage(scores)` devuelve el promedio.

2. **Determinar la calificación del estudiante**
   - La función `getGrade(score)` utiliza **condicionales `if / else if / else`** para devolver la letra de calificación según el puntaje.
   - Casos especiales:
     - `100` → `"A++"`
     - `90 - 99` → `"A"`
     - `80 - 89` → `"B"`
     - `70 - 79` → `"C"`
     - `60 - 69` → `"D"`
     - `0 - 59` → `"F"`

3. **Verificar si el estudiante pasó**
   - La función `hasPassingGrade(score)` devuelve `true` si la calificación no es `"F"`.
   - Se reutiliza la función `getGrade()` para evitar duplicar lógica.

4. **Generar un mensaje para el estudiante**
   - La función `studentMsg(totalScores, studentScore)` combina todo:
     - Calcula el promedio.
     - Determina la calificación.
     - Verifica si pasó o falló.
   - Se utiliza **template strings** (backticks `` ` ``) para insertar variables dentro del mensaje.
