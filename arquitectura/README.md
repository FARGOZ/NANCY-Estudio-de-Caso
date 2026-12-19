# Arquitectura de NANCY

[NANCY](../README.md) · [Capturas](../galeria/README.md) · [Decisiones](../decisiones.md) · [Pruebas](../validacion.md)

Los diagramas siguen una materia desde la matrícula hasta la consulta de la definitiva. Las relaciones se presentan como modelo conceptual.

## Contexto y responsabilidades

Administración organiza la matrícula. El docente trabaja con la asignación de su materia. Coordinación supervisa el acta. La estudiante consulta su información desde su cuenta.

![Roles alrededor de NANCY y sus responsabilidades dentro del recorrido.](contexto.svg)

## Componentes

Las vistas PHP construyen las pantallas y los controladores reciben los formularios y acciones solicitadas desde JavaScript. Los modelos utilizan PDO para acceder a la base relacional.

![Navegador, aplicación PHP y base de datos académica.](componentes.svg)

## Relación de los datos

La matrícula ubica a la estudiante en una ficha. La asignación vincula al docente y la materia con el mismo grupo. La calificación relaciona la matrícula con esa asignación.

![Modelo conceptual de sede, programa, ficha, matrícula, docente y calificación.](datos.svg)

## Recorrido académico

La ficha conecta las vistas de administración, docencia y consulta individual. Las pantallas del caso usan la misma sede y el mismo grupo ficticio.

![Secuencia de matrícula, asignación docente, planilla y consulta.](recorrido.svg)

## Cálculo de la definitiva

Los cortes usan el promedio de las notas registradas en cada uno. NANCY combina esos promedios con las ponderaciones del caso y redondea la definitiva a dos decimales.

![Resultado 4,39 calculado a partir de tres cortes con pesos de 35, 35 y 30 por ciento.](calculo.svg)

## Estados del acta

El cierre deja la planilla en consulta para el docente. Un perfil de supervisión puede administrar la reapertura cuando se requiere un ajuste.

![Acta abierta, decisión de cierre, acta cerrada y posible reapertura.](acta.svg)

## Preparación del entorno local

La aplicación necesita el esquema base y una preparación de sus módulos. Para las capturas se combinaron definiciones de tablas con las migraciones del repositorio. La base de demostración se cargó con datos ficticios.

![Preparación de la aplicación y de una base aislada para obtener capturas.](instalacion.svg)

[Revisar decisiones](../decisiones.md) · [Volver a NANCY](../README.md)
