# Modelo de Entidad Relación
![01_Base de Datos ](https://user-images.githubusercontent.com/66374347/99094824-540d0080-25a2-11eb-9416-52f3f01072ef.jpg)

# [Primera versión del producto mínimo viable ](https://codesandbox.io/s/bumpy-roads-webapp-sswb0)

# Inventarió de servicios 
## Información de Usuario  
Post /usuario  ---> Crea un usuario  
JSON {   
teléfono: Número de teléfono,  
nombre: Nombre de usuario,  
apellido: Apellidos,  
email: Correo electrónico,  
password : Contraseña}  


Put /usuario ---> Modifica un Usuario  
JSON {  
id: Id del usuario  
teléfono: Número de teléfono,  
nombre: Nombre de usuario,  
apellido: Apellidos,  
estado: (Valores a tomar: activo, inactivo)  
email: Correo electrónico}  

Put /pass/cambiar -> Actualiza la contraseña de un usuario (Solo para usuarios  
JSON {  
id: Id del usuario,  
password: Contraseña actual,  
nuevoPass: Nueva contraseña}  

Post / pass / recuperar -> JSON {email: Correo electrónico} -> Envía un correo con un código para actualizar (Solo para usuarios)
Post / pass / confirmar -> JSON {email: Correo electrónico,
password: Nueva contraseñal,
código: código enviado} -> Actualiza la contraseña de un usuario (Solo para usuarios)

INFORMACION DE RECOLECCION DE BACHES

Get / baches -> Obtener Baches de la zona
Post / bache id (id del bache) -> Registro Bache 
Post / bache -> JSON ( 
Posición,
Nivel de Gravedad,
Longitud,
Velocidad,
Valor X Acelerómetro,
Valor Y Acelerómetro,
Valor Z Acelerómetro)  -> Crea un bache

Get / baches/ bache id (id del bache) / Usuarios/ usuario id (id del usuario) -> Notificacion (bache( Listbaches: [Id del bache 1, Id del bache 2, …]}     ) JSON ( 
Posición,
Nivel de Gravedad,
Longitud,
Velocidad,
Valor X Acelerómetro,
Valor Y Acelerómetro,
Valor Z Acelerómetro)  -> Reconocimiento Bache
Post / Notificacion -> JSON ( 
Mensaje1, Mensaje2,…) -> Registrar notificaciones
