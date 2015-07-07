## Como usuario registrado deseo dar eliminar publicación del producto
no estan complicado lo unico que se deberia chequear es q nadie alla postado por el producto
claro y de ahi trabajas en la base de datos buscando el producto y eliminado de la base de datos y de la pagina y actualiazando los productos publicados por el subastador.

## Como usuario registrado deseo ofertar un producto
le puse dos pq solo tenes q ser usuario registrado y pq solo tenes q poner una necesidad
yo mas que nada x el tema a la hr d alamacenar en la bd, pero no hay mucha diferencia
va esa necesidad la tiene q ver solo el subastador

##Como usuario registrado deseo comentar para obtener conocimiento
bueno no lo veo dificil por eso le puse 2 es mandarle esa pregunta al q publico el producto
y q el mismo responda.
creo q era aninomo el comentario
pero estaria bueno q figuro en la base de datos el nombre usuario para tener un control

##Como usuario registrado quiero ver las preguntas a mis subastas
el listar lo puedo hacer a partir las preguntas q se hacen y esta en la bd

##Como usuario registrado deseo dar respuesta a comentario
para mi es muy paarecido al anterior
por eso puse 2
ya q tiene q responder a esa persona
ya q es un comentario y solo lo ven ellos 2

no creo q seria un 3
jaja pq tenes q tener un usuario en la bd para q se responda a ese usuario
ahi me meti
al codigo
me quedo con 3


##Como usuario registrado deseo poder ver todos mis reportes
tenes q hacer consultas a la base de datos
de la cantidad de productos q tenes subastados
de las cantidad de productos q rechazaste
de la cantidad de productos q fueron
concretados
la cantidad de comntarios
cantidad de subastas ganadas
cantidad de subastas no ganadas
es algo extenso
xq son varias consultas, tenes q diferenciarlas bien, hay q separarlas bien, etc. quisas no sea tanto pero va a llevar bastante tiempo

##Como usuario registrado deseo poder modificar el monto de la oferta mientras no se haya terminado la subasta
a veo bastante facil ademas d controla q no haya terminado
hay q controlar eso
del tiempo
si pero eso es parte d otra historia
en esta hay q controlar q no haya terminado

##Como usuario registrado deseo ver el historial de productos ganados en la subasta
porq es solo mostrar las subasta q gano, con una consulta a la bd

##Como usuario registrado deseo ver el historial de subastas no ganadas
idem anterior

##Como usuario registrado deseo poder eliminar la cuenta para poder desvincularme del sistema
puse 3 pq tenemos q eliminar de la bs, y tenemos q contemplar con el caso q halla publicado un producto
y q halla subastado por un producto
y cuando halla comentado
en ese caso deberiamos informar y no eliminar nosotros de la subasta
sino ya tendria q elevar el puntaje, xq costaria mas
si tiene ofertas o subastas en curso, se le avisa q no se puede dar d baja sin antes eliminar las subastas u ofertas, y q se vaya con las historias d usuario correspondientes
para cada cosa

##Como usuario registrado deseo resetear la contraseña por olvido
igual esta depende de como queramos hacer q se resetee
si es con mail y todo eso
y q tiene q registrar si se encuentra la bd

##Como usuario deseo registrarme por redes sociales
bueno puse 5
pq estoy con eso
y tenes q trabajar con el api de facebook y crear una aplicacion y son muchos pasos que tenes q hacer trabajar con una clave privada
y una publica
y tener un token
si va despues la google es igual y asi con todas

##Como usuario registrado deseo poder brindar puntos a productos favorables
ademas aca es dar puntos, nada mas
yo me guio por lo q dice la historia0:44
no pienso mas alla, asi punteo yo
pero aca es brindar, osea ves un producto y le das puntos nada mas en la misma pagina d la subasta

##Como administrador deseo eliminar un producto por no cumplir con las condiciones
no es tan facil como se ve, hay q obtener la subasta para el administrador, hay q chequear el porque de q la subasta no cumpla las condiciones y demas cosas q seguro iran surgiendo
ahhh yo creo q se evalua antes de publicar
pq no tiene q estar un producto listado y q no cumple las condiciones
yo creo q tiene q tener una categoria
q tiene q tener una foto
q tiene q tener un tiempo establecido
q tiene q tener una descripcion del producto, y q el precio base tiene q estar en 1 peso
va lo vi por ese lado
sisi pero como controlas q la foto no sea nada obseno, q la descripcion no diga cosas fuera de lugar, o el titulo, o el precio sea exagerado
cosas asi0:56
ademas tmb controlabamos x puntaje
si eran muy negativos tmb se le avisaba al administrador
claro si y se le tiene q comunicar al usuario q publico el producto

##Como usuario deseo tener un sistema de ayuda para mejorar el uso del sistema
y q me diga un listado de las ayudas basica q se encuentren
si eso
yo me confundi con lo de busqueda
pero tenes q buscar q ayuda necesitas
y despues sino tenes resultados puedas contactar con los admin

##Como usuario registrado deseo poder cambiar mis datos personales
podes cambiar todos los datos personas y el correo
si cambias el correo como haces tenes q mandar un mensaje al correo q registraste y sino existe en la base de datos
y asi como los datos tenes q mandar un mensaje a tu correo q modificaste los datos
igual el nombre d usuario no deberia cambiar
creo q no seria correcto
osea, nunca vi algo asi
y q pasa si te olvidas
el nomb de usuario
va no se si lo vimso en otra historia
te manda un email con tu nombre d usuario
eso seria como un id, es algo unico
q no deberia cambiar

##Como administrador deseo eliminar las publicaciones que se realizan sobre un producto
yo entendi otra cosa
entendi sobre las necesidades sobre un porducto
producto
pq del otro lado es mas entre dos personas
y creo q eso no podemos involucrarnos nosotros pq es mas privado
ero el admin tendria q poder ver las necesidades
???
acordate q el admin es tmb un usuario registrado q puede publicar
Jose guillermo Marti
si pero los comentarios entre 2 personas no tendria poder ver
pero si las necesidades

##Como administrador deseo eliminar las publicaciones que se realizan sobre un producto
ehh puse 2
pq tenemos q ver la comunicacion entre ambos
yo creo q es muy pareciada a la de un comentario entre dos usuarios comunes
Alejandro Valdez
claro, se guardaria en la BD no?
Jose guillermo Marti
va si y no jaja estaria bueno para tener un listado de sugerencias y ver lo q esta fallando
va nose eso es discutible pero creo q es aparte
Alejandro Valdez
claro x eso, habria q ver si son enviados directamente x mail o guardados en la bd para q despues el admin los pudiera ver
igual sea como sea no cambio mi puntaje yo
no lo veo tan complicado
Jose guillermo Marti
no yo tampoco pero tenesmos q evaluar eso
yo creo q tiene q ser guardado en bd
y tiene q ser informado en correo q te mandaron un mensaje
igual q un comentarios entre usuarios comune s
Alejandro Valdez
claro, creo q asi seria mejor
ademas el admin podria ver un listado ordenado de preguntas
y responder las q se les antojes

##Como usuario registrado deseo hacerle preguntas a los administradores


##Como usuario deseo poder tener un sistema de busqueda para ayudas
pero bueno estaba contemplada
como la contemplamos le pongo 2

#Como usuario registrado deseo quitar la oferta del producto
hay q contemplar q no vaya ganando1:26
y ademas hay q actualizar la bd por parte subastador y del usuario q publico el prod

##Como usuario registrado deseo recibir notificaciones a mi correo
jajaj ya lo contemplamos con todas las q hicimos tenemos q ver como hacer es buscar la drie en la bd
y trabajar en la bd

##como usuario registrado quiero ver los detalles de una subasta
bueno tiene que hacer consulta en base de datos para saber propietario, fecha, punntos, categoria, imagen, descripcion, con opcion de ofertar, preguntar

puntos 3

##Como usuario registrado deseo poder ver las ofertas a mi subastas
consultar a la base de datos y recuperar todas las ofertas a esa subasta con opcion 
punto 2

## Como usuario registrado deseo elegir el ganador de  una de mis subastas
Tenes revisar que la fecha de vencimiento este cumplida, selecionar el ganador de la lista de oferta por necesidad, escribir en el historial de ventas, notificar ganador
Puntos 3

##Como usuario registrado deseo ver filtrado por categorías
Lo que hay q hacer es ir a la tabla categoría, recuperar todas las subastas de dicha categoría, y mostrarlas en pantalla

##Como Administrador deseo poder ver reportes entre dos fechas de altas subastas realizadas por un usuario registrado
Revisar que las 2 fechas ingresadas sean validas,recuperar de la bd las subastas filtrando por 2 fechas,listar resultados, disponibles para admin 
Puntos 3

##Como Administrador deseo poder ver reportes entre dos fechas de altas usuarios registrados.
Idem anterior pero con usuarios, cambiando solo por tabla clientes

Puntos 2

##Como usuario Registrado deseo poder ver mis ofertas en general
Idem con ganadas,perdidas,pendientes, ya realizadas

Puntos 1

##Como usuario Registrado deseo poder ver mis ofertas en pendientes
Revisar que se halla elegido un ganador, ver tabla ofertas con fecha y usuario y subasta
puntos 3

##Como usuario registrado deseo poder modificar el monto de la oferta mientras no se haya terminado la subasta
Se verifica que no halla finalizado la subasta, modificar el monto y guardalo en la bd
Puntos 2

##Como usuario registrado deseo poder cambiar mis datos personales
Ir a la tabla usuarios, listarlos, modificarlos y actualizar la tabla usuarios con los nuevos datos, verificar usuarios repetidos y correo electronico

Puntos 3

##Como usuario registrado deseo quitar la oferta del producto
tengo q ver si la subasta no esta finalizada

Puntos 2

##Como usuario registrado deseo resetear la contraseña por olvido 
Tengo que ingresar el correo para ser verificado en la tabla usuario si exxiste, y generar una nueva pass, y actualizar el pass en la tabla de usuarios, y enviar por mail el nuevo pass.

Puntos 3

##Como usuario  deseo registrarme por redes sociales
tenes que crearte un app de las redes sociales por ejemplo Facebook, y google +, y enlazarlo con el servidor de la pagina.

Puntos 5

##Como usuario registrado deseo poder brindar puntos favorables a una subasta
para el ultimo
Como usuario registrado puede puntar como like o dislike, a un producto que esta en tiempo de subasta.
Actualizar la base de datos de productos en la cantidad de like, y solo se vota una ves por usuario

puntos 3 
##Como administrador deseo eliminar ofertas que se realizan sobre una subasta
Se manda un com unicado a la persona que realizo ese comentario o necesidad 
Puntos 3

##Como usuario registrado deseo hacerle preguntas a los administradores 
Se manda un mensaje a los admin, por dudas o consultas en la parte de ayuda, y buscar y listar de bd

puntos 2

##Como usuario  deseo poder tener un sistema de busqueda para ayudas
tengo que tener un filtrado de todas las ayudas que tengo, para una busque mas efectiva sobre el problema o cuestion.

puntos 2

##Como usuario registrado deseo recibir notificaciones 
Tengo q poder recibir notificaciones de productos ganados,mensajes de admin,recupero de contraseña,ofertas recibidos, comentarios recibidos, respuestas a comentarios,subasta finalizadas.

puntos 3

## Como administrador deseo poder enviar mensajes a los usuarios registrados
Listar los usuarios y poderle a mandar al usuario en cuestion

Puntos 2