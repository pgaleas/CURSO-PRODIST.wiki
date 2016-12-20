Ice proporciona dos herramientas básicas para el manejos de aplicaciones distribuidas: **IceGrid** y **IcePatch2**. La combinación de estas aplicaciones permite hacer realidad el concepto de _transparencia de localización_, un elemento esencial en cualquier sistema distribuido.


# IceGrid
Facilita la gestión, depuración y despliegue de aplicaciones distribuidas.

## Componentes de IceGrid
### IceGrid Registry
Es el que determina que objetos son parte de una aplicación. El _Registry_ es un componente clave en el sistema. Pueden existir varios _Registry_ en un Grid, pero sólo uno por cada aplicación distribuida.
Por otro lado, IceGrid requiere que cada nodo del sistema ejecute el servicio _IceGrid Node_. A través de esta aplicación, IceGrid determina que computadores están disponibles para la ejecución de componentes de la aplicación.
IceGrid Registry contiene información sobre:
 + los objetos remotos conocidos por el sistema distribuido, 
 + las aplicaciones actualmente desplegadas 
 + los nodos de computo disponibles, etc.

Además IceGrid incluye una interfaz de usuario que permite controlar todas sus características. Existe una aplicación de linea de comando llamada `icegridadmin` 


 

# IcePatch2
Servicio de despliegue de software



