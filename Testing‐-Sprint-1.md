# US- 01- Registrar usuario
Caso de prueba: Se quiere registrar un nuevo usuario con información única (usuario, correo), datos personales completos y asignación de rol, además debe tener la posibilidad de editar y eliminar usuarios existentes.

1. Listar usuarios:
Al ir a gestión de usuarios (solo visible para administradores), se listarán todos los usuarios existentes del sistema con sus estadísticas resumidas y podremos acceder al botón de crear nuevo usuario.

📊 Funcionalidades mostradas:

Tarjetas de estadísticas (Total usuarios, Usuarios activos, por roles, etc.)
Tabla con todos los usuarios (usuario, nombre, correo, rol, estado, fecha de creación)
Filtros por rol y búsqueda
Botones de editar y eliminar por cada usuario
Botón principal "Nuevo Usuario"

<img width="1572" height="730" alt="image" src="https://github.com/user-attachments/assets/4393d440-80f6-4f09-92dd-33d7597b5192" />


2. Crear usuario:
En el formulario modal, nos pedirá todos los campos obligatorios: nombre completo, nombre de usuario único, correo electrónico único, contraseña segura, rol del sistema y estado activo/inactivo.

📝 Campos del formulario:

Nombre Completo: Nombre y apellidos del usuario
Usuario: Nombre de usuario único para login
Correo: Email único para comunicaciones
Contraseña: Mínimo 6 caracteres
Rol: Admin, Usuario, Editor, Agile Coach
Estado: Activo/Inactivo

<img width="1588" height="728" alt="image" src="https://github.com/user-attachments/assets/12e18c65-a37f-4775-ab73-1adea6b77bef" />

# US- 02- Editar usuario
1. Editar usuario:
Los administradores pueden editar cualquier información del usuario, incluyendo cambio opcional de contraseña. Los campos se pre-cargan con la información actual.

✏️ Funcionalidades de edición:

Actualización de datos personales
Cambio de rol (solo administradores)
Activar/desactivar usuario
Cambio opcional de contraseña
Validación de datos únicos

<img width="1586" height="736" alt="image" src="https://github.com/user-attachments/assets/dfe37316-2c74-42e5-9fc3-e4916cb95194" />

# US- 03- Vista según rol

Caso de prueba: Como Administrador, quiero que cada rol vea solo las funciones que le corresponden, garantizando control de vistas y API por permisos.

1. Vista de Administrador:
Al iniciar sesión con rol "admin", el usuario tiene acceso completo al sistema incluyendo gestión de usuarios, todas las configuraciones y funcionalidades administrativas.

🔐 Funcionalidades visibles para Admin:

Gestión de Usuarios (crear, editar, eliminar)
Estadísticas completas del sistema
Acceso a todas las secciones del sidebar
Configuraciones avanzadas
Reportes y analytics
Gestión de roles y permisos

<img width="1581" height="731" alt="image" src="https://github.com/user-attachments/assets/58a00855-336d-46f5-a8db-f15acc172579" />

2. Vista de Usuario editor:
Al iniciar sesión con rol "editor", se muestra la vista más básica con acceso solo a funcionalidades esenciales y su perfil personal.

👤 Funcionalidades visibles para Usuario:

Dashboard personal básico
Su perfil y configuraciones personales
Reportes de su área específica
Sin acceso a: Gestión administrativa, configuraciones de sistema, datos de otros usuarios

<img width="1590" height="708" alt="image" src="https://github.com/user-attachments/assets/0db0e693-c4c9-4fa0-afb1-8059227bbcd5" />


# US- 04- Crear Tribus

Caso de prueba: Se quiere crear una tribu con un nombre único, el nombre de su líder y una descripción, además debe tener la posibilidad de eliminar

1. Listar la tribu: Al ir a gestión de tribus, se listarán las tribus existentes y podremos ir al botón de crear nueva tribu


<img width="1365" height="538" alt="image" src="https://github.com/user-attachments/assets/cb2eb8e2-0896-4d71-b5f0-0ca7a73619ed" />


2. Crear la tribu: En el formulario, nos pedirá nombre, líder y descripción (Fin de la tribu, cuantas células asociadas tiene, etc)


<img width="429" height="358" alt="image" src="https://github.com/user-attachments/assets/797665a8-feec-40e8-b49f-ce0e8ec0d2c6" />


Conclusión: Se crean y se listan adecuadamente las tribus.

# US-05- Registrar células

Caso de prueba: se quiere registrar una célula y asociarla a una tribu, además poder editar sus integrantes y eliminar la célula si se desea.

1. Creación de célula: Al momento de ir a nueva célula, nos pedirá el nombre de la célula, la tribu a la que está asociada, el nombre del agile coach encargado y el product owner. Además, con cuantos puntos de sprint cuenta, el número de miembros, la velocidad promedio y el costo promedio del trabajo.

<img width="1365" height="567" alt="image" src="https://github.com/user-attachments/assets/970314ad-0a56-4791-835e-36b8c961f511" />


2. Listado de células: Al crear la célula, se va listar la célula y se va a actualizar la cantidad de células, la velocidad promedio, el costo y los puntos de sprint

<img width="1365" height="575" alt="image" src="https://github.com/user-attachments/assets/0b4c91ce-ad25-44d4-9a80-6d2339ebf829" />


3. Actualización de dashboard: Cuando agregamos una célula nueva, se actualiza en tiempo real el dashboard, con las células activas, la velocidad promedio de las células, los puntos totales de sprint de las células y el costo total calculado


<img width="1365" height="440" alt="image" src="https://github.com/user-attachments/assets/5f47579d-b709-424b-940d-6a184a1e47c0" />


4. Relación con tribus: Al crearse la célula, se muestra una lista desplegable de las tribus disponibles para que la célula se asocie a una de ellas.


<img width="455" height="387" alt="image" src="https://github.com/user-attachments/assets/b88ea524-6aaa-41cc-a25c-f57910be412e" />

Conclusión: Se crean y se listan adecuadamente las células, además de actualizarse el dashboard.

# US- 06- Configurar Células

Caso de prueba: Se quiere añadir un integrante a la célula, con su nombre, rol y línea de conocimiento

1. Al momento de ir al botón de "Ver miembros" en cada una de las células, veremos sus miembros listados con su nombre, rol y línea de conocimiento


<img width="1362" height="594" alt="image" src="https://github.com/user-attachments/assets/473cceee-3c9e-4126-b04b-c049f6e6a2ce" />


2. Al ir al botón de agregar miembro, nos pedirá su nombre, su rol y su línea de conocimiento para agregarlo a la célula

<img width="453" height="333" alt="image" src="https://github.com/user-attachments/assets/14d31ac6-1d8f-4ec0-9721-e4023db59334" />


Conclusión: Se pueden agregar correctamente miembros a las células con nombre, rol y línea de conocimiento.

# US-07- Puntos de Sprint

Caso de prueba: Validar que al configurar un Q se verifique su duración, cantidad de sprints que tendrá el Q y la duración de los mismos, y confirmar que se crea correctamente el Q 

1.Dirigirse a la pestaña de "Sprints", donde se observa el botón de configurar Q y el Q que se encuentre activo en el momento.

<img width="1919" height="913" alt="image" src="https://github.com/user-attachments/assets/58b7b6c1-a00b-4a7e-9b6f-e1b3e0ded205" />

2. Al dar clic al botón "configurar Q" se despliega un panel donde se observan las caracterìsticas que tendrà el Q a crear, el usuario podrá seleccionar dichas características y en función de lo seleccionado se realizarán las validaciones correspondientes para asegurar la correcta definición del Q.

<img width="1919" height="994" alt="image" src="https://github.com/user-attachments/assets/6af638c3-c9e5-420c-a73d-97dd00275fd6" />

3. Al dar clic al botón "Guardar configuración de Q" se puede observar que se configura y guarda correctamente el Q con las características seleccionadas por el usuario y debidamente validadas por el sistema.

<img width="1656" height="286" alt="image" src="https://github.com/user-attachments/assets/66c21fdd-2a00-4f37-acca-ffc70f659370" />

# US-08- Puntos de Sprint

Caso de prueba: Se quieren asignar los puntos planeados por sprint de un Q

1. Para poder asignar los puntos de los sprints en la planeación de un Q, primero se debe crear un Q para poder seleccionarlo en la pestaña de planificación.


<img width="1919" height="869" alt="image" src="https://github.com/user-attachments/assets/dc35b307-3338-4a32-91d4-9e89424fee3c" />


2. Luego en la pestaña de planificación se debe escoger el Q creado y seleccionar la tribu asociada que trabajara en este Q.


<img width="1919" height="864" alt="image" src="https://github.com/user-attachments/assets/f4b1df29-e957-498d-bec5-06b4cdff30c4" />


3. Se da en el boton que dice generar sprints.


<img width="1919" height="864" alt="image" src="https://github.com/user-attachments/assets/68f0e5a3-f991-4973-afd1-05ab6aedc951" />



4. Esto generara los sprints que fueron planificados en el Q y ahora se prodran editar cuantos puntos fueron planeados para cada sprint.


<img width="1919" height="871" alt="image" src="https://github.com/user-attachments/assets/350cbab1-8a3c-42f7-823c-b09528a63a83" />


Conclusión: Se pueden asignar los puntos planeados para cada sprint en la sesión y estos sprints se crean automaticamente dependiendo de la configuración al momento de crear el Q.
