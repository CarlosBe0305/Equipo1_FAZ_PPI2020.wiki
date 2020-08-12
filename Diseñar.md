
# Prototipo Sucio o de Baja Fidelidad
![p1](https://user-images.githubusercontent.com/66378453/88743520-889ba000-d10a-11ea-99eb-7186e04d654d.PNG)
![p2](https://user-images.githubusercontent.com/66378453/88743530-8f2a1780-d10a-11ea-9e73-36553210ee6e.PNG)
![8](https://user-images.githubusercontent.com/66705180/90031180-8e54c200-dc82-11ea-93be-8ea2819bb8c1.PNG)
![10](https://user-images.githubusercontent.com/66705180/90030660-eccd7080-dc81-11ea-82c9-dc66494a1bab.PNG)
![9](https://user-images.githubusercontent.com/66705180/90030659-ec34da00-dc81-11ea-9d7d-752cae3f1a81.PNG)
![1](https://user-images.githubusercontent.com/66705180/90030650-ea6b1680-dc81-11ea-9dfc-9c4bb557b1b6.PNG)
[p5 2](https://user-images.githubusercontent.com/66378453/88856997-1931b900-d1bb-11ea-90a0-74417b40439a.PNG)
![p6](https://user-images.githubusercontent.com/66378453/88857990-e5f02980-d1bc-11ea-96bd-f355428d481f.PNG)
![p8 1](https://user-images.githubusercontent.com/66378453/88858372-83e3f400-d1bd-11ea-86f5-11f6e20fb2f1.PNG)
![4](https://user-images.githubusercontent.com/66705180/90031626-0e7b2780-dc83-11ea-9499-c35293827df7.PNG)
![p7](https://user-images.githubusercontent.com/66378453/88743587-aa952280-d10a-11ea-981b-d4cd55cd2d17.PNG)

# Historias de Usuario y Criterios de Aceptación

> ## 1. COMO usuario no registrado NECESITO registrarme en la aplicación PARA ser reconocido por esta y poder hacer uso de los servicios que brinda
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
> > Dado que el usuario haya ingresado sus datos en los campos y estos sean válidos y estos no estén ya almacenados en la base de datos, cuando el usuario presione el botón de REGISTRARSE, entonces la aplicación los ingresara a la base de datos y permitirá al usuario ingresar a la aplicación.

> > Escenario 2:
> > Dado que el usuario haya ingresado sus datos en los campos de Registro y estos no sean validos y no estén ya almacenados en la base de datos, cuando el usuario presione el botón de REGISTRARSE, entonces la aplicación le enviara un mensaje que le notifique al usuario que esos datos no son validos y debe de cambiarlos.

> > Escenario 3:
> > Dado que el usuario haya ingresado sus datos en los campos de Registro y estos sean validos y ya estén almacenados en la base de datos, cuando el usuario presione el botón de REGISTRARSE, entonces la aplicación le enviara un mensaje que le notifique al usuario que esos datos ya han sido registrados en la base de datos y debe de cambiarlos.

> > Escenario 4:
> > Dado que el usuario haya ingresado sus datos en los campos de Registro y algunos de estos están vacíos, cuando el usuario presione el botón de REGISTRARSE, entonces la aplicación le enviara un mensaje que le notifique al usuario que algunos de los campos están vacíos y debe de completarlos


> ## 2. COMO usuario ya registrado en la aplicación NECESITO iniciar sesión PARA ser reconocido por esta y poder hacer uso de los servicios que brinda.
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
> > Dado que el usuario haya ingresado sus datos en los campos y estos sean válidos y estos estén ya almacenados en la base de datos, cuando el usuario presione el botón de INICIAR SESIÓN, entonces el sistema permitirá al usuario ingresar a la aplicación.

> > Escenario 2:
> > Dado que el usuario haya ingresado sus datos en los campos de Inicio de sesión y estos sean validos y no estén almacenados en la base de datos, cuando el usuario presione el botón de INICIAR SESIÓN, entonces la aplicación le enviara un mensaje que le notifique al usuario que esos datos no están almacenados en la base de datos y que debe de registrarse.

> ## 3. COMO usuario NECESITO editar mi perfil PARA mantener mi información actualizada y personalizar mi experiencia
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
> > Dado que el usuario quiera editar los datos de su perfil y estos nuevos datos no estén almacenados en la base de datos, cuando el usuario presione el botón de EDITAR, entonces el sistema guardara los cambios en la base de datos. 

> > Escenario 2:
> > Dado que el usuario quiera editar los datos de su perfil y estos nuevos datos estén almacenados en a base de datos, cuando el usuario presione el botón EDITAR, entonces el sistema le informara al usuario que estos datos ya son existentes.

> ## 4. COMO conductor NECESITO que se me notifique cuando haya un bache cerca a mi ubicación PARA esquivarlo y así evitar accidentes
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
> > Dado que el usuario tenga activado el modo conducción cuando se encuentre en la base de datos un bache cercano a su ubicación, entonces la aplicación le avisará al usuario a través de una notificación de voz.

> ## 5. COMO conductor NECESITO ver las rutas que cuentan con un mejor estado PARA tener un recorrido menos riesgoso en cuanto a la cantidad de baches en las vías
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
Dado que el usuario se encuentra en modo conducción cuando la vía predeterminada para llegar al Destino no se encuentra en el mejor estado, y el sistema reconoce que hay vías alternas en mejor estado, entonces el sistema le recomendará estas vías al usuario.


> ## 6. COMO conductor NECESITO un asistente de voz PARA responder a las notificaciones y no poner en riesgo mi vida apartando la vista de la vía, teniendo así un recorrido mas seguro.
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
Dado que el usuario reciba una notificación Cuando deba proporcionar alguna información al sistema Entonces el asistente de voz sera utilizado para ello.

> ## 7. COMO usuario NECESITO ver el mapa completo de Medellín PARA poder navegar en él y mantenerme Informado de cuales son las vías con mejor y peor estado para Conducir
> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
Dado que el Usuario se encuentre en el Modo Exploración cuando deslice sobre el Mapa en la Pantalla, Entonces podrá visualizar las zonas del Mapa que no eran Visibles.

> > Escenario 2:
Dado que el Usuario se encuentre en el Modo Exploración cuando realice el gesto de acercar sobre el Mapa en la Pantalla, Entonces tendrá una imagen mas cercana de la zona en la que realizo el gesto.

> > Escenario 3:
Dado que el Usuario se encuentre en el Modo Exploración cuando realice el gesto de alejar sobre el Mapa en la Pantalla, Entonces tendrá una imagen mas lejana de la zona en la que realizo el gesto.


> ## 8. COMO usuario NECESITO poder acceder a una barra de búsqueda PARA poder consultar los lugares que necesito indagar, explorar y saber información como los baches en el recorrido de su encuentro y las vías alternas para un óptimo trayecto.

> ### CRITERIOS DE ACEPTACIÓN
> > Escenario 1:
Dado que el usuario se encuentre en la aplicación, cuando haga click en la barra de búsqueda, entonces podrá ingresar el nombre del lugar del que desea saber información.

> > Escenario 2:
Dado que el usuario haya ingresado el nombre de un lugar en la barra de búsqueda, cuando el usuario presione en uno de los resultados, entonces podrá ver la información que requiere de ese lugar.

> > Escenario 3:
Dado que el usuario ingrese a la barra de búsqueda un lugar que no sea reconocido por el sistema, cuando presione buscar en la barra, entonces el sistema enviará un mensaje al usuario donde le notifique que no se ha encontrado un resultado con ese lugar.
# Mapa de Historias de Usuario
![Mapa de Historias](https://user-images.githubusercontent.com/55889668/88864769-8c432b80-d1cb-11ea-960b-ea6dc75d4ca1.PNG)

# [Prototipo de alta fidelidad con navegabilidad](https://xd.adobe.com/view/a3df8e33-85aa-4482-a8f1-f630e5789ddf-f68c/?fullscreen)


