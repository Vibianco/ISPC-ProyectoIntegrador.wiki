En este sprint 3 se logra realizar los siguientes requerimientos del producto:


Frontend:
* Se incorpora formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones. 
* Conexión con el backend para el registro e inicio de sesión.
* Conexión con backend para almacenar los datos de los productos/servicios y detalles de producto/servicios en la DB a través del modelo en Django.

Backend:
* Definición de la Api Rest y los endpoints necesarios para las funcionalidades de:
> Registro de usuarios.
> Login de usuarios.
> Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
> Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd.

Tareas pendientes para el proximo sprint:
Crear formulario reactivo para la pagina de contactos
Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. 
Token validación del login con JWT.