# 1. Alcance del producto

El MVP se centrará en desarrollar una versión funcional básica de la solución que permita validar el modelo de seguimiento y análisis de rendimiento de células y talentos, integrando la captura y visualización de datos esenciales.

## Incluye en el MVP:

* Gestión de usuarios y roles

* Creación y autenticación de usuarios. Roles: Administrador, Agile Coach y Miembro de la Célula.

* Control de accesos según rol.

* Registro y organización de estructuras de trabajo. Creación y gestión de Tribu y Célula (por parte de Admin y Agile Coach).

* Asignación de integrantes y líneas de conocimiento.

* Carga de datos y configuración inicial

* Carga de archivo con datos planeados por célula y talento para cada sprint.

* Definición de número de sprints por Q y puntos de sprint asignados.

* Registro y consulta de productividad

* Miembros registran objetivos cumplidos (planeados y no planeados).

* Cálculo básico del rendimiento colectivo e individual en porcentaje.

* Visualización y reportes básicos

* Tablero con rendimiento de cada célula y de cada talento.

* Comparativa de planeado vs ejecutado.

* Alertas iniciales

* Alerta visual básica para subejecución o sobrecarga.

## No incluye en el MVP (futuras fases)

* Integración de inteligencia artificial para proyecciones.

* Alertas avanzadas de costos y sobrecarga con predicciones.

* Métricas avanzadas por línea de conocimiento.

* Automatización de reportes y exportaciones personalizadas.

* Integraciones con otras herramientas (Jira, Asana, etc.).


# 2. Dimensiones del sistema y requisitos no funcionales

## Dimensiones del sistema

1. Tiempos esperados en el sistema

Tiempo de respuesta promedio: < 2 segundos para consultas y visualización de datos.

Tiempo máximo de carga de reportes grandes: < 5 segundos para reportes con más de 10.000 registros.

Tiempo de autenticación: < 2 segundos desde el inicio de sesión hasta el acceso a la vista inicial.

2. Cantidad estimada de usuarios

Usuarios concurrentes: 50 – 100 en horas pico.

Usuarios totales registrados: Entre 300 y 500 (incluyendo todas las tribus y células de la organización en la fase inicial).

Distribución de roles:

10% Administradores

20% Agile Coaches

70% Miembros de células

3. Carga esperada del sistema

Peticiones por segundo: Promedio de 5–10 solicitudes/segundo en horario laboral.

Volumen diario de datos ingresados: 200–500 registros nuevos (objetivos, métricas, actualizaciones).

Volumen histórico anual: Aproximadamente 200.000 registros (incluyendo métricas por sprint, datos de usuarios y reportes).



## # Requisitos no funcionales:

* Rendimiento
-Respuesta en tiempo real para consultas y generación de métricas.

-Escalabilidad horizontal para aumentar capacidad si crece el número de usuarios.

* Seguridad
-Autenticación con usuario y contraseña cifrada.

-Control de accesos basado en roles (RBAC).

-Comunicación cifrada con HTTPS/TLS 1.2 o superior.

-Políticas de sesión segura con expiración automática.

* Usabilidad
-Interfaz responsiva y accesible desde desktop y dispositivos móviles.

-Navegación intuitiva con menús claros por rol.

-Tableros con visualización gráfica de datos clave.

* Accesibilidad
-Cumplimiento con estándar WCAG 2.1 nivel AA. (Personas con discapacidad)

-Contrastes de color y tipografía legible para personas con visión reducida.

* Disponibilidad
-Uptime mínimo del 99.5% mensual.

-Capacidad de recuperación ante fallos en menos de 1 hora.

* Mantenibilidad
-Código modular para facilitar actualizaciones.

-Documentación interna y en la Wiki de GitHub.


# 3. Modelado del dominio

## Principales entidades que actúan en el sistema: 

1. Usuario

* Persona que interactúa con el sistema.

* Atributos: id, nombre, correo, rol, contraseñaHash.

*Roles: Administrador, Agile Coach, Miembro de la célula.

2. Tribu

* Conjunto de células con objetivos comunes.

* Atributos: id, nombre, descripcion, lider.

3. Célula

* Equipo de trabajo dentro de una tribu.

- Atributos: id, nombre, tribuId.

4. Integrante

* Miembro de una célula con una capacidad asignada y línea de conocimiento.

* Atributos: id, nombre, celulaId, capacidadAsignada, tareas asignadas, línea de conocimiento.

5. Línea de Conocimiento

* Especialidad o área de conocimiento de un integrante.

* Atributos: id, nombre, descripcion, integrantes

6. Q (Quarter)

* Periodo de tiempo compuesto por varios sprints.

* Atributos: id, fechaInicio, fechaFin, numeroSprints.

7. Sprint

* Ciclo de trabajo con objetivos planeados.

* Atributos: id, fechaInicio, fechaFin, puntosPlaneados, puntosRealizados.

8. Ítem

* Tarea o historia de usuario asignada a un integrante.

* Atributos: id, titulo, categoriaEsfuerzo, tipo (planeado/no planeado).

9. Registro de Productividad

* Datos que relacionan el trabajo planeado y ejecutado para calcular rendimiento.

*Atributos: id, integranteId, sprintId, puntosCompletados, puntosPlaneados, rendimientoPorcentaje.

10. Alerta

* Notificación de condiciones especiales como subejecución, sobrecarga o costos excesivos.

* Atributos: id, tipo, mensaje, fecha, estado.

Diagrama de clases:

<img width="1324" height="3840" alt="Qtrack clases _ Mermaid Chart-2025-08-13-033658" src="https://github.com/user-attachments/assets/ca595ac9-0ae7-4fa1-a09c-149904107ee5" />


# 4. Descripción de los componentes del sistema

El sistema estará dividido en componentes modulares que trabajarán de forma integrada bajo una arquitectura cliente-servidor con persistencia en base de datos y soporte para analítica de rendimiento.

1. Frontend (Interfaz de Usuario)
Función: Permitir la interacción directa del usuario con el sistema, mostrando datos, métricas y permitiendo el ingreso de información según el rol.

Subcomponentes: 
Módulo de Autenticación: Formulario de login y gestión de sesiones.

Panel de Administración: Gestión de tribus, células, integrantes y sprints.

Dashboard de Rendimiento: Visualización de KPIs, alertas y reportes.

Módulo de Registro de Objetivos: Para que los miembros actualicen tareas y objetivos cumplidos.

Tecnologías:

Lenguaje: JavaScript/TypeScript

Framework: React.js

Bibliotecas: Chart.js / Recharts (gráficas), TailwindCSS (estilos), Axios (consumo de API).

2. Backend (Lógica de Negocio y API)

Función: Gestionar la lógica del sistema, procesar los datos y exponer APIs para el frontend.

Subcomponentes:

Módulo de Gestión de Usuarios y Roles: Control de accesos y permisos.

Módulo de Productividad: Cálculo de rendimiento individual y colectivo.

Módulo de Gestión de Sprints y Q: Creación, modificación y asignación.

Módulo de Alertas: Generación de notificaciones por bajo rendimiento, sobrecarga o costos.

Módulo de Proyecciones con IA: Predicciones de desempeño futuro.

Tecnologías:

Lenguaje: JavaScript/TypeScript

Framework: Next.js (con API Routes) o Node.js con Express

IA: TensorFlow.js o integración con Python vía microservicio Flask.

3. Base de Datos
Función: Almacenar toda la información persistente del sistema.

Subcomponentes:

Tablas de Usuarios, Tribus, Células, Integrantes, Líneas de Conocimiento, Sprints, Items, Registros de Productividad y Alertas.

Procedimientos almacenados: Cálculo de métricas y filtros.

Tecnologías:

Motor: MySQL

4. Subsistema de Autenticación y Seguridad

Función: Proteger el acceso al sistema y garantizar que los datos se transmitan y almacenen de forma segura.

Tecnologías:
BCrypt para encriptar contraseñas.

5. Subsistema de Reportes y Visualización
Función: Generar informes dinámicos y gráficos interactivos de rendimiento.

Tecnologías:

Bibliotecas gráficas: Chart.js, Recharts.

Exportación: PDF (ReportLab o jsPDF) y Excel (SheetJS).

6. Subsistema de Notificaciones y Alertas
Función: Enviar alertas automáticas a Agile Coach y Administrador cuando se detecte bajo rendimiento, sobrecarga o problemas de costos.

Tecnologías:

Notificaciones en tiempo real: WebSockets (Socket.IO).

Correo electrónico: Nodemailer.


# 5. Diagrama de componentes del sistema

<img width="3401" height="3840" alt="Component diagram _ Mermaid Chart-2025-08-13-034044" src="https://github.com/user-attachments/assets/fe6134b7-8184-42e8-8b8c-fc1653b0bd7f" />




