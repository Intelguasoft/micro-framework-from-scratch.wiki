# µFramework desde cero

## Patron MVC

- **M** => Model (_Modelo_)
- **V** => View (_Vista_)
- **C** => Controller (_Controlador_)


En esta sección del curso vamos a hablar sobre **MVC**, el cual es un Patron de desarrollo de software. Este fue adoptado por la comunidad de desarrolladores desde la decada del 70, el cual divide las responsabilidades de una aplicación en tres areas:

1. **Model:** Administra/contiene todas las reglas de negocio donde se trabaja con toda la información de nuestra aplicación, como por ejemplo consultar, grabar información, etc.

1. **View:** Es la responsable de la parte visual de nuestra aplicación, por ejemplo cuando nos dirigimos a la ruta _'/empleado/crear'_ nos devuelve una vista con un formulario para crear un nuevo empleado. Esta area es la responsable del layout de nuestra aplicación

1. **Controller:** Como su nombre lo indica, controla toda la lógica de nuestra aplicación, él va a entender que cada petición hecha por medio de las rutas hacia nuestra aplicación.

![Ciclo de vida de una petición MVC](./images/life-cicle-mvc.png "Ciclo de vida de una petición MVC")

Imaginémonos que un usuario acceda a la ruta '[https://www.app.com/login]()', el inicializador de nuestra aplicación va a pasar la petición para un controlador, el debe entender que acción debe realizar, en este caso debe devolver una vista con el formulario de _login_, una vez devuelto el formulario, el usuario ingresara la información de login (_usuario/contraseña_), nuevamente esa acción llegara a un controlador por medio del ruteo, el controlador hará la acción necesaria, se comunicara con el modelo para comprobar si existe en la base de datos un registro con ese _usuario/contraseña_.

El modelo contienen las reglas de acceso a nuestra base de datos, y el hará esa consulta y devolverá nuevamente esa información al controlador, el controlador si esos datos existieran en la base de datos tomara una decision, si no existiera el tomara otra decision, una vez que el login sea satisfactorio, el devolverá al usuario por ejemplo una pagina en un area según los privilegios del usuario logueado. En caso de que el logueo sea erróneo el devolverá un mensaje de error informando sobre el resultado.

Es un concepto bien simple, espero que con este ejemplo haya quedado mas claro el ciclo de vida de una petición **MVC**

Nos vemos en la [siguiente entrada](estructura-carpetas)
