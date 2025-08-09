¡Bienvenido a la wiki de QTrack!

# Sprint 0

# 1. Descripción del problema y su solución software

Actualmente, existe una desalineación entre las herramientas de seguimiento utilizadas y la realidad operativa de las células de trabajo y sus talentos. Esto se traduce en falta de trazabilidad sobre la contribución real de cada miembro y equipo respecto a los OKR, dificultad para priorizar tareas y dimensionar la capacidad real de las células, y ausencia de alertas tempranas que adviertan sobre subejecución, sobrecarga de trabajo o costos excesivos. Adicionalmente, no se cuenta con información confiable y en tiempo real que permita medir la productividad desde una perspectiva individual y colectiva, afectando la toma de decisiones estratégicas y la optimización de recursos.

Descripción de la solución software
La solución propuesta es una plataforma inteligente de gestión y análisis de rendimiento, desarrollada con front-end en React, back-end en Next.js y base de datos MySQL, que integra datos clave de ejecución y estimación de las células. El sistema permitirá:

1. Control de accesos para distintos roles (consulta, administrador, PO, Agile Coach).

2. Medición de rendimiento colectivo por célula/tribu y rendimiento individual por talento.

3. Comparación de compromisos planificados vs no planeados, ponderando su impacto.

4. Registro de subejecución y actividades fuera de planeación.

5. Cálculo del sizing dominante por célula y línea de conocimiento.

6. Identificación de líneas de conocimiento con mayor contribución.

7. Generación de alertas de costos y proyecciones de desempeño mediante IA.

8. Carga de archivos con la planificación por sprint y por talento para facilitar la integración de datos.

Con estas capacidades, la herramienta permitirá obtener métricas precisas, generar informes y alertas en tiempo real, y alinear la operación diaria de las células con los objetivos estratégicos de la organización, optimizando la productividad y controlando los costos.


# 2. Roles en el equipo

Sara Pineda Luján ([spinedal@eafit.edu.co](mailto:spinedal@eafit.edu.co)): BackEnd Developer

Samuel Valencia Loaiza ([svalenci41@eafit.edu.co](mailto:svalenci41@eafit.edu.co)): FrontEnd Developer

James Andrey Valencia Cano ([javalenci6@eafit.edu.co](mailto:javalenci6@eafit.edu.co)): UX

Juan Pablo Jiménez Quiroz ([jpjimenezq@eafit.edu.co](mailto:jpjimenezq@eafit.edu.co)): Tester



# 3. Público objetivo y contexto


## 1. Tipos de usuarios: 

* Administrador: En este rol, se pueden agregar tablas y contenidos para que los PO y agile coach registren sus tribus y comiencen a hacer trazabilidad de sus procesos.

* Agile Coach: Es quien registra su célula e ingresan datos en las tablas (Como integrantes, líneas de conocimiento, etc.). También registra cuántos puntos de sprint tendrá cada sprint, y cuántos sprints tiene cada Q. 

* Miembro de la célula: Es quien puede revisar sus datos de productividad y agregar cuales objetivos cumplió en el día.

## 2. Sistemas de software que interactúan


* Base de datos MySQL: Almacena toda la información de sprints, tareas, métricas, usuarios y configuraciones.

* Front-end en React: Interfaz web para interacción con los usuarios.

* Back-end en Next.js: Procesa la lógica de negocio, integra datos y gestiona la comunicación con la base de datos.

* Herramientas de carga de datos (archivos Excel/CSV): Para importar planeaciones y resultados.

* Módulo de IA: Genera proyecciones de rendimiento y posibles alertas predictivas.



## 3. Hardware que interactúa 

* Computadores de escritorio y portátiles: Para que administradores y usuarios interactúen con el sistema desde la red corporativa.

* Servidores en la nube (AWS): Hospedan la base de datos, el back-end y el front-end.


Diagrama de contexto:

https://www.mermaidchart.com/play?utm_source=mermaid_js&utm_medium=editor_selection&utm_campaign=playground#pako:eNp9kMtOAjEUhl_lZPajgaUxJsMkA5OAAo1xUVwc2gKjnZb0ohLjw7h07SPwYnZmIDSQeFb9zn9u_T8TprlIbpKV1O9sg8bBeL5QEML65drgdgOP1qOptO3STWQ043WlKusMcm2eT8qAHqqBC7DCvFUsvCeVqJemzbH9j_QSo5acTh_gGrJ1JQXkGtnmIArFF-rsFhJ2ihrpVKLDlTY1wiwcwV6jgQUtjFYuDf0wF8hcpA3pIBS30r34cFcvNhJHQbSiuZKj0xYmOzIbR3pJJ_tf7mX7kTL758xSrQyKYI9nzhs8jSA9ShpXgmvChlaQCMovRWPAE4l2kT6d5hZ2sNXG7b9dMMdeLswgTe-g6GAQQ36EDosWhx0MWxjFUJ4Kb9MmQfpH-cC9jkdnXEacfP0B1Dis4w










