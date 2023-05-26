# Reunión 25/05 - Sprint 3:

Verificamos los puntos requeridos para el Sprint 3:

## Frontend:

* Incorporar formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones. 

* Diseño de los formularios:
- Deberán estar conformados por input types acorde al dato que se va a ingresar (https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
- Deberán informar al usuario mediante mensajes personalizados (Validaciones)
- Deberán respetar los colores semánticos que propone Bootstrap, https://getbootstrap.com/docs/5.0/utilities/borders/ Por ej. 
1. <span class="border border-success"></span>
2. <span class="border border-danger"></span>
* Conexión con el backend para el registro e inicio de sesión.
* Conexión con backend para almacenar los datos de los productos/servicios y detalles de producto/servicios en la DB a través del modelo en Django.
- Opcional: Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. Ej. para acceder al tablero de control o bien, para acceder al registro de productos/servicios.

## Backend:

* Definición de la Api Rest y los endpoints necesarios para las funcionalidades de:
* Registro de usuarios.
* Login de usuarios.
* Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
* Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd según proyecto: 
- El rol ADMIN pueda ver la lista de usuarios registrados y el listado de los productos/servicios/suscripción según corresponda.
- El rol USUARIO registrado solo que pueda ver su Dashboard para editar su perfil.
* Los datos serán consumidos desde la Base de datos MySQL.
- OPCIONAL: Token validación del login con JWT.

***

Dividimos las tareas:

* Viviana: Backend (Registro de usuarios, tablero de control)
* Pablo: Backend (Login de usuarios, alta de 3 productos)
* Danna: Frontend (Registro)
* Maria: Frontend (Login)
* Braian: Frontend (Crear rifa)

Verificamos que poseemos las mismas versiones para el backend:

* Python: 3.11.3
* Django: 4.2.1

> Fecha de próxima reunión: 31/05/23 - Estimativo para verificar avances

> Fecha de entrega: 02/06/23