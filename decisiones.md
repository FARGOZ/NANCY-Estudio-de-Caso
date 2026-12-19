# Decisiones técnicas

[NANCY](README.md) · [Capturas](galeria/README.md) · [Arquitectura](arquitectura/README.md) · [Pruebas](validacion.md)

## Dar contexto a cada calificación

**Decisión.** La calificación se vincula a la matrícula y a una asignación docente. Esas referencias permiten recuperar el grupo, la materia y el periodo cuando otra persona consulta la planilla.

**Punto de revisión.** Si un estudiante cambia de grupo o repite una materia, conviene revisar el contexto de cada matrícula antes de interpretar sus resultados.

## Mantener visibles los cortes

**Decisión.** Mostrar las notas por corte y calcular la definitiva desde los promedios de esos cortes. En el caso de Luna esa estructura permite reconstruir el 4,39 a partir de 4,2, 4,4 y 4,6.

**Coste.** La persona que consulta necesita distinguir los valores registrados, los promedios y la definitiva. Es especialmente importante cuando aún hay cortes por registrar.

## Distinguir edición, cierre y consulta

**Decisión.** La planilla de docencia admite la edición mientras el acta está abierta. Al cerrarla, la planilla queda en solo lectura para el docente. La reapertura corresponde a los perfiles de supervisión.

**Punto de revisión.** Un cambio posterior debe ser explicable. NANCY conserva información del cierre y cuenta con un registro de cambios de calificaciones.

## Mostrar el resultado en el portal de cada estudiante

**Decisión.** La vista estudiantil reúne sus programas y materias, con el desglose disponible para consultar una asignatura.

**Punto de revisión.** El estudio solo muestra el grupo y las cuentas ficticias. Una evaluación institucional del manejo de datos requeriría una revisión más amplia de los módulos y los permisos.

[Consultar las pruebas](validacion.md) · [Volver a NANCY](README.md)
