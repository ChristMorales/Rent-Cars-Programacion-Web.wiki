En cuanto al Frontend del Sprint 3 debemos incorporar formularios reactivos de Registro y Login para la autenticación y formularios para la manipulación (Alta) de servicios/productos/suscripción, según el caso con sus respectivas validaciones. Los formularios deben diseñarse de acuerdo a las siguientes especificaciones:
- Deberán estar conformados por input types acorde al dato que se va a ingresar (https://developer.mozilla.org/es/docs/Web/HTML/Element/input)
- Deberán informar al usuario mediante mensajes personalizados (Validaciones)
- Deberán respetar los colores semánticos que propone Bootstrap, https://getbootstrap.com/docs/5.0/utilities/borders/ 
Por ej. <span class="border border-success"></span>
        <span class="border border-danger"></span>
Debemos plantear la conexión con el backend para el registro e inicio de sesión y para almacenar los datos de los productos/servicios y detalles de producto/servicios en la DB a través del modelo en Django. Como propuesta opcional podemos agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. Ej. para acceder al tablero de control o bien, para acceder al registro de productos/servicios.
En lo que respecta al Backend debemos definir la Api Rest y los endpoints necesarios para las funcionalidades de:
- Registro de usuarios.
- Login de usuarios.
- Registro / Alta de al menos 3 productos/servicios/suscripción ( solo desde el rol Administrador, mediante su panel de control).
- Tablero de control (Gestión) o Dashboard con módulos planteados en la maquetación del FrontEnd según proyecto y teniendo en cuenta que el rol ADMIN pueda ver la lista de usuarios registrados y el listado de los productos/servicios/suscripción según corresponda, que el rol USUARIO registrado solo pueda ver su Dashboard para editar su perfil y que los datos serán consumidos desde la Base de datos MySQL. Como propuesta opcional podemos crear un Token validación del login con JWT.
