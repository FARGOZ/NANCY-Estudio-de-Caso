# Pruebas e investigación educativa

[NANCY](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Decisiones](decisiones.md)

## Qué se comprobó en local

Se ejecutó una copia de NANCY con PHP y MariaDB en un entorno separado. Para preparar las pantallas se usaron las definiciones de tablas que necesitaba el caso, las migraciones de la aplicación y registros creados para el ejercicio.

| Comprobación | Resultado observado |
| --- | --- |
| Abrir el directorio administrativo | Se cargaron las matrículas de Luna y Mateo vinculadas al mismo grupo. |
| Cargar la planilla del profesor titular | Aparecieron las dos matrículas asociadas con la materia del ejercicio. |
| Guardar notas para tres cortes | NANCY calculó 4,39 para Luna con notas de 4,2, 4,4 y 4,6. |
| Cerrar el acta | El estado cambió a cerrada. La planilla del docente quedó en solo lectura y conservó el resultado. |
| Consultar desde la cuenta de Luna | La nota de 4,39 apareció en su vista individual. |
| Abrir la vista de notas a 390 píxeles | Se verificó la presentación de la consulta en una pantalla de ese ancho. |

Estas comprobaciones se limitan al grupo ficticio y a los flujos de matrícula, planilla, cierre y consulta que muestra el estudio.

## Una pregunta para estudiar con estudiantes

**¿Mostrar el peso de cada corte ayuda a interpretar la nota definitiva?**

Propondría una actividad con dos versiones de un informe ficticio. Ambas mostrarían los mismos resultados. Una pondría el peso junto a cada corte y la otra agruparía los pesos en una nota al pie. Las personas participantes explicarían cómo se obtiene la definitiva y qué información cambia cuando se registra una nueva nota.

- **Medida principal.** Proporción de explicaciones que identifican correctamente la contribución de cada corte.
- **Medida complementaria.** Tiempo para localizar los pesos y número de consultas de aclaración.
- **Diseño.** Alternar el orden de las versiones, usar ejercicios equivalentes y presentar resultados agregados.

<details>
<summary>Ejemplo de la actividad</summary>

Los cortes de una materia son 4,2, 4,4 y 4,6. Sus pesos son 35 %, 35 % y 30 %. Multiplica cada nota por su peso y suma los tres aportes para obtener 4,39.

</details>

La actividad se propone para una evaluación futura. El estudio documenta el funcionamiento comprobado del aplicativo en la demostración local.

[Volver a NANCY](README.md) · [Recorrer las capturas](galeria/README.md)
