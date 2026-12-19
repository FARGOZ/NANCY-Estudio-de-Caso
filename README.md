<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="NANCY · Gestión académica y seguimiento de la formación. Cuaderno de notas y ficha estudiantil.">
</picture>

<h1 align="center">¿Qué cambia cuando se cierra un acta de calificaciones?</h1>

<p align="center">NANCY organiza la matrícula, los grupos y las calificaciones de una institución educativa. Este caso sigue a una estudiante ficticia desde su matrícula hasta la consulta de su resultado, pasando por la planilla del docente.</p>

<p align="center"><a href="galeria/README.md">8 capturas</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

![Directorio de matrículas del aplicativo NANCY con el grupo ficticio del caso.](galeria/matricula.png)

*Demostración local. El programa, los nombres, los números de documento y las calificaciones son ficticios.*

## Del trazo al código

Luna Ríos está matriculada en un grupo de **Gestión ambiental aplicada**. La ficha identifica el grupo, su sede y su periodo. Para la materia **Registro de observaciones**, NANCY asocia la planilla con la matrícula y con el docente asignado.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Recorrido de NANCY. Matricular, organizar el grupo y registrar las calificaciones.">
</picture>

Diego registra **4,2**, **4,4** y **4,6** en los tres cortes del ejercicio. NANCY calcula la definitiva de **4,39** al aplicar las ponderaciones de **35 %, 35 % y 30 %**. Cuando el acta se cierra, el docente consulta la planilla sin editarla.

![Planilla de NANCY con el acta cerrada para la materia Registro de observaciones.](galeria/cierre.png)

## La misma materia desde la cuenta de Luna

Luna abre sus calificaciones y consulta el resultado asociado a su grupo. La vista estudiantil presenta la información de su propia trayectoria académica.

![Consulta individual de calificaciones en la cuenta ficticia de Luna.](galeria/consulta.png)

[Recorrer los pantallazos](galeria/README.md) · [Ver la consulta en móvil](galeria/README.md#vista-m%C3%B3vil)

## Implementación

**Mi aporte.** Lideré el proyecto y trabajé en la arquitectura y el frontend. El desarrollo fue colaborativo con Leider Ferney Mesa Quintana, responsable de backend, base de datos y documentación.

**Tecnologías.** PHP con estructura MVC, JavaScript, Bootstrap, PDO y MySQL o MariaDB. La aplicación enlaza sede, programa, grupo, matrícula y asignación docente para ubicar cada nota en su contexto.

![Relaciones entre sede, programa, grupo, matrícula, asignación y calificación.](arquitectura/datos.svg)

[Ver arquitectura](arquitectura/README.md) · [Leer decisiones técnicas](decisiones.md) · [Consultar pruebas e investigación](validacion.md)

**Alcance.** El estudio de caso se preparó para el portafolio. Las capturas se tomaron en una instalación local de la versión revisada. El código fuente de NANCY se conserva en su repositorio privado.

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
