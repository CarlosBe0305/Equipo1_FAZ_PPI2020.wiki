# Modelo de Entidad Relación
![Modelo_Entidad_Relacion](https://user-images.githubusercontent.com/66378453/94028424-7b550780-fd81-11ea-903d-608bd00527de.PNG)


# Primera versión del producto mínimo viable
## [Primera versión en Codesandbox](https://codesandbox.io/s/bumpy-roads-webapp-sswb0)

# Inventarió de servicios 
### Get / Usuarios -> Registros de Usuario 
Get / Usuarios/ usuario id (id del Usuario) -> Registro de Usuario 
Post / usuario -> JSON ( 
teléfono: Número de teléfono,
nombre: Nombre de usuario,
apellido: Apellidos,
email: Correo electrónico
password : Contraseña)  -> Crea un usuario

Put / usuario /: id (Id del usuario) -> JSON (
teléfono: Número de teléfono,
nombre: Nombre de usuario,
apellido: Apellidos,
estado: (Valores a tomar: activo, inactivo)
email: Correo electrónico)  -> Modifica un Usuario

Post / pass / cambiar -> JSON (id: Id del usuario,
password: Contraseña actual, 
nuevoPass: Nueva contraseña] -> Actualiza la contraseña de un usuario (Solo para usuarios

Post / pass / recuperar -> JSON {email: Correo electrónico} -> Envía un correo con un código para actualizar (Solo para usuarios)
Post / pass / confirmar -> JSON {email: Correo electrónico,
password: Nueva contraseñal,
código: código enviado} -> Actualiza la contraseña de un usuario (Solo para usuarios)

Get / Usuarios / usuario /:IdUsuario (Id del usuario)  Retorna la lista del usuario a los que está asociado un usuario
Post / Usuarios / usuario -> JSON (idUsuario: id del Usuario,
ListUsuarios: [Id del Usuario 1, Id del Usuario 2, …]} 

INFORMACION DE RECOLECCION DE BACHES

Get / baches -> Registros de Baches
Get / bache id (id del bache)  Registro Bache 
Post / bache -> JSON ( 
Posición,
Nivel de Gravedad,
Longitud,
Velocidad,
Valor X Acelerómetro,
Valor Y Acelerómetro,
Valor Z Acelerómetro)  -> Crea un bache

Post / baches / bache -> JSON (idbache: id del bache,
Listbaches: [Id del bache 1, Id del bache 2, …]} 

Get / baches/ bache id (id del bache) / Usuarios/ usuario id (id del usuario)  Notificacion (bache( Listbaches: [Id del bache 1, Id del bache 2, …]}     ) JSON ( 
Posición,
Nivel de Gravedad,
Longitud,
Velocidad,
Valor X Acelerómetro,
Valor Y Acelerómetro,
Valor Z Acelerómetro)  -> Reconocimiento Bache
Post / Notificacion -> JSON ( 
Mensaje1, Mensaje2,…)
