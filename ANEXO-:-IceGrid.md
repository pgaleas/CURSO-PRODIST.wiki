# Introdución 
Icegrid es un sistema de localización y activación de aplicaciones Ice. En este contexto definiremos Grid Computing como computadores (relativamente económicos) conectados a una red, para realizar ciertas tareas como si fueran un solo computador.
Una posible configuración de grid sería por ejemplo un conjunto de computadores en red ejecutando programas idénticos. Cada cumpator en el grid sería un clon  de los demás con la misma capacidad para ejecutar tareas.
El desarrollador debe escribir el código que se ejecuta en el grid y Ice es el encargado de generar la comunicación entre los componentes de esta aplicación. Sin embargo, el escribir la aplicación en cuestión es sólo una parte de todo el trabajo, existen una serie de otros desafíos asociados a este proceso de desarrollo:
* ¿Cómo instalar  y actualizar las aplicaciones en los computadores del grid?
* ¿Cómo llevar un registro de los servidores que corren actualmente en el el grid?
* ¿Cómo se puede distribuir la carga en los computadores del grid?
* ¿Cómo migrar un servidor de un computador al otro?
* ¿Cómo puedo agregar rápidamente un computador al grid?

Por supuesto, todas estos problemas están presente en muchos aplicaciones distribuidas y IceGrid ofrece una solución para cada una de ellos.

A continuación se presenta un resumen las principales características de IceGrid:
* **Servicio de Localización** : Como parte de su servicio de localización, IceGrid que los clientes puedan conectarse en forma indirecta con sus servidores, generando aplicaciones más confiables y resilientes a cambios en los requerimientos.
Aparte de IceGrid, está disponible también la aplicación IceDiscovery, la cual es una implementación más liviana para aplicaciones que no requieran de todas las funcionalidades de IceGrid.
* **Servicio de Activación según Demanda (On Demand)** : La activación de un servidor (server activation) corresponde a iniciar un proceso en un servidor. IceGrid posee la capacidad de activar servidores según la demanda, es decir, cuando un cliente intenta acceder a un objeto que está almacenado (hosted) en un servidor. Normalmente esta activación ocurre como producto de una conexión indirecta (indirect binding) y es totalmente transparente para el usuario.
* **Distribución de Aplicaciones** : IceGrid ofrece una manera una manera adecuada para distribuir aplicaciones a un conjunto de computadores, sin la necesidad de utilizar un sistema de archivos compartido o escribir scripts complicados. Simplemente se debe configurar un servidor de IcePatch2 y dejar que IceGrid haga el trabajo de bajar todos los archivos necesarios y mantenga todo sincronizado. 
* **Replicación y Balanceo de Carga** : IceGrid ofrece un sistema de replicación en base a la agrupación de adaptadores de objetos (provenientes de distintos servidores) en un sólo adaptador virtual. Durante la conexión indirecta (indirect binding), un cliente puede ser conectado con el endpoint de cualquiera de estos adaptadores. Además, IceGrid monitorea la carga de cada uno de cada computador y puede usar esta información para decidir qué endpoint entrega al cliente.
* **Sesiones y Asignación de Recurso**s : IceGrid utiliza sesiones para asignar un recurso (objeto) a un servidor. IceGrid previene a los demás clientes del uso del recurso hasta que el cliente libere el objeto o la sesión expire. Las sesiones potencian la seguridad a partir del uso de mecanismos de autenticación que pueden ser integrados con el ruteador Glacier2.
* **Tolerancia a Fallos Automática** : Ice soporta el reintento automático (retry) y la tolerancia a fallas (failover) en los proxies que cuentan múltiples endpoints. 



