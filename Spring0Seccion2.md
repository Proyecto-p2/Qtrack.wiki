# Sección 2

# 1. Requisitos funcionales

1. Gestión de usuarios y roles

* El sistema debe permitir crear, editar y eliminar usuarios.

* Debe asignar roles con permisos diferenciados: Administrador, Agile Coach y Miembro de célula.

2. Registro y gestión de tribus

* El Administrador debe poder registrar tribus en el sistema.

* Debe poder asociar una o varias células a cada tribu.

3. Registro y gestión de células

* El Agile Coach debe poder registrar su célula y asignarla a una tribu existente.

* Debe registrar integrantes, líneas de conocimiento y roles de cada miembro.

4. Configuración de sprints y Qs

* El Agile Coach debe poder definir cuántos sprints conforman un Q.

* Debe poder asignar puntos de sprint a cada sprint.

5. Registro de objetivos y tareas

* El Agile Coach debe registrar los objetivos planeados para cada sprint.

* El Miembro de la célula debe poder registrar objetivos cumplidos diariamente.

* El sistema debe diferenciar entre tareas planeadas y no planeadas.

6. Medición de productividad

* El sistema debe calcular la productividad colectiva por célula y tribu.

* El sistema debe calcular la productividad individual de cada miembro.

7. Alertas tempranas

* El sistema debe generar alertas de subejecución cuando las tareas completadas sean menores al porcentaje esperado.

* Debe generar alertas por sobrecarga de trabajo y costos excesivos.

8. Carga de datos de sprint

* El sistema debe permitir cargar datos con información de planificación y resultados por sprint. Lo realiza el agile coach.

9. Reportes y visualización de métricas

* El sistema debe mostrar reportes gráficos y tabulares del rendimiento.

* Debe permitir filtrar información por Q, sprint, célula o integrante.

10. Proyecciones con IA

* El sistema debe predecir el rendimiento esperado de una célula o miembro con base en datos históricos.

11. Historial de rendimiento

* El sistema debe almacenar y permitir consultar el historial de métricas de cada célula e integrante.



# 2. Exploración de antecedentes 


* 1. Jira
Descripción: Plataforma líder en gestión ágil, seguimiento de incidencias, sprints, backlogs y reportes totalmente personalizables.

Diferenciador con nuestra solución: Jira es muy potente para gestión de tareas y seguimiento, pero no está especializada en medir productividad individual/colectiva por contribución ni generar alertas tempranas basadas en carga y costos como planeas implementar.

URL: https://www.atlassian.com/es/software/jira

* 2. Asana

Descripción: Herramienta flexible de gestión de trabajo, con vistas estilo Kanban, línea de tiempo, reportes, automatizaciones e IA aplicada a recomendaciones y seguimiento de metas.

Diferenciador: Asana ofrece una interfaz intuitiva y visual, ideal para gestión de tareas, pero no mide métricas específicas como el impacto de objetivos planeados vs no planeados, ni productividad por línea de conocimiento.

URL: https://asana.com/es

* 3. Shortcut

Descripción: Software de gestión ágil con enfoque en historias de usuario, sprints, roadmaps, objetivos (Objetives/Key Results) y documentación interna integrada. Incluye un asistente IA que genera tareas automáticamente.

Diferenciador: Shortcut conecta objetivos estratégicos con tareas y permite documentación integrada, pero no está diseñado para alertas de costos, ni evaluación detallada de aporte individual vs colectivo por talento como nuestro sistema.

URL:https://www.shortcut.com/