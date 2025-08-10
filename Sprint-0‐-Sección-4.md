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
- Respuesta en tiempo real para consultas y generación de métricas.

- Escalabilidad horizontal para aumentar capacidad si crece el número de usuarios.

* Seguridad
-Autenticación con usuario y contraseña cifrada.

-Control de accesos basado en roles (RBAC).

-Comunicación cifrada con HTTPS/TLS 1.2 o superior.

- Políticas de sesión segura con expiración automática.

* Usabilidad
- Interfaz responsiva y accesible desde desktop y dispositivos móviles.

- Navegación intuitiva con menús claros por rol.

- Tableros con visualización gráfica de datos clave.

* Accesibilidad
- Cumplimiento con estándar WCAG 2.1 nivel AA. (Personas con discapacidad)

- Contrastes de color y tipografía legible para personas con visión reducida.

* Disponibilidad
- Uptime mínimo del 99.5% mensual.

- Capacidad de recuperación ante fallos en menos de 1 hora.

* Mantenibilidad
- Código modular para facilitar actualizaciones.

-Documentación interna y en la Wiki de GitHub.


# 3. Modelado del dominio



