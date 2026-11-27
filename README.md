# Actividad_boletin1
¡Entendido! Quieres el README desde el punto 1 hasta el 5, incluyendo los datos de tu proyecto.

# Boletín de Calificaciones

## Datos del proyecto

- **Nombre del proyecto:** Boletín de Calificaciones
- **Estudiante:** Keren Eunice Gonzalez Peguero
- **Asignatura:** Programación Básica
- **Lenguaje:** C#
- **Entorno:** Visual Studio
- **Tipo de aplicación:** Windows Forms

## 1. Descripción

Este proyecto consiste en crear una aplicación en C# que permite registrar las calificaciones de un estudiante y conocer su situación académica.

El programa calcula el promedio de cada asignatura y determina si está aprobada, en recuperación o reprobada.

## 2. Objetivo

Aplicar los conocimientos básicos de programación en C#, utilizando variables, constantes, condiciones y controles de Windows Forms para calcular promedios y mostrar resultados académicos.

## 3. Datos de entrada

Los datos que el usuario debe ingresar son:

- **Nombre:** nombre del estudiante.
- **Tanda:** Matutina o Vespertina.
- **Asignatura:** Matemática, Lengua Española, Ciencias Naturales, Inglés e Informática.
- **Calificaciones:** cuatro notas correspondientes a los cuatro períodos.
- **Asistencia:** indicar si cumple con el mínimo de asistencia del 80 %.

## 4. Proceso

El programa realiza los siguientes pasos:

1. Verifica que el nombre del estudiante no esté vacío.
2. Comprueba que se haya seleccionado una tanda y una asignatura.
3. Verifica que las cuatro calificaciones sean números entre 0 y 100.
4. Suma las cuatro calificaciones y divide el resultado entre cuatro.
5. Determina la situación de cada asignatura:
   - 70 o más: Aprobada.
   - De 60 a 69.99: En recuperación.
   - Menos de 60: Reprobada.
6. Si el estudiante no cumple con la asistencia mínima del 80 %, la asignatura queda reprobada.
7. Calcula el promedio general y cuenta las asignaturas aprobadas, en recuperación y reprobadas.

## 5. Datos de salida

El programa muestra:

- Nombre de la asignatura.
- Promedio obtenido.
- Situación de cada asignatura.
- Promedio general del estudiante.
- Cantidad de asignaturas aprobadas.
- Cantidad de asignaturas en recuperación.
- Cantidad de asignaturas reprobadas.
- Situación académica general.
