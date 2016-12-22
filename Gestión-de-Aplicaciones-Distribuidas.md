Ice proporciona dos herramientas básicas para el manejos de aplicaciones distribuidas: **IceGrid** y **IcePatch2**. La combinación de estas aplicaciones permite hacer realidad el concepto de _transparencia de localización_, un elemento esencial en cualquier sistema distribuido.


# IceGrid
![IceGrid](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/images/IceGrid-Scheme.png)
Figura 1 : Esquema de IceGrid

Es un servicio que permite la localización y la activación de servidores. En otras palabras, facilita la gestión, depuración y despliegue de aplicaciones distribuidas.
IceGrid permite a los clientes el usar _proxies indirectos_,  los cuales no contienen ni nombres de servidores, ni números IP, ni números de puertos. IceGrid puede activar servidores según la demanda, es decir, cuando un cliente los solicita por primera vez. 
IceGrid también posee algunas funciones avanzadas para:
- Replicación y balanceo de carga con mecanismos de recuperación de errores.
- Asignación de servidores a clientes.
- Monitoreo
- Distribución de aplicaciones
- Despliegue centralizado de aplicaciones.


## Componentes de IceGrid

### IceGrid Registry
Es el que determina que objetos son parte de una aplicación. El _Registry_ es un componente clave en el sistema. Pueden existir varios _Registry_ en un Grid, pero sólo uno por cada aplicación distribuida.
IceGrid Registry contiene información sobre:
 + los objetos remotos conocidos por el sistema distribuido, 
 + las aplicaciones actualmente desplegadas 
 + los nodos de computo disponibles, etc.

### IceGrid Node
Por otro lado, IceGrid requiere que cada nodo del sistema ejecute el servicio _IceGrid Node_. A través de esta aplicación, IceGrid determina que computadores están disponibles para la ejecución de componentes de la aplicación. _IceGrid Node_ es básicamente un proceso para poner en marcha y monitorear servidores. En cada máquina en la cual corren servidores asociados a IceGrid, debe correr un proceso de _IceGrid Node_. En donde cada _IceGrid Node_ se comunica con el _IceGrid Registry_ para mantener a este último sobre el status de los servidores.

En el ejemplo de la Figura 1, la máquina en donde se ejecuta el _Registry_ no ejecuta ni servidores ni el Node. Sin embargo es común que que lo haga. En el caso de que una máquina efectivamente ejecute el Registry y también el Node, se pueden colocar ambos en un mismo proceso, utilizando la siguiente configuración: `IceGrid.Node.CollocateRegistry=1`


### Herramientas de Administración
Además IceGrid incluye herramientas de administración para el usuario que permite controlar todas sus características: una aplicación de linea de comando llamada `icegridadmin` y otra interfaz gráfica llamada `icegridgui`.

### Conceptos Básicos
Algunos de los conceptos básicos que maneja IceGrid se describen a continuación:
- **Nodo** : Corresponde a una instancia de _IceGrid Node_, el cual identifica a un "nodo lógico" que no tiene por que ser un computador físico, pudiendo haber más de un un _IceGrid Node_ ejecutándose en un mismo computador, que a su vez podría estar vinculado a un mismo Registry o a distintos.
- **Servidor** : Identifica, mediante un nombre único, a un programa que se ejecutará en un _Nodo_. Incluye los atributos y propiedades que puedan ser necesarios para su configuración. Nótese que el programa a ejecutar puede ser también un Cliente o incluso un programa que no tiene nada que ver con Ice.
- **Adaptador de Objetos** : Incluye datos específicos de un adaptador de objetos utilizado en un servidor Ice, incluyendo endpoints, objetos bien conocidos, etc.
- **Aplicación** : Se refiere al conjunto de servicios, objetos y su respectiva configuración que conforman la aplicación distribuida. Las descripciones de aplicaciones se pueden almacenar en la base de datos de IceGrid y también se pueden exportar como archivos XML.
 
## Configuración de IceGrid

## Ejecutando IceGrid         


# Creando Una Aplicación Distribuida


# IcePatch2
Servicio de despliegue de software



