
# Prototipo Sucio o de Baja Fidelidad
![1](https://user-images.githubusercontent.com/66705180/90037888-581b4080-dc8a-11ea-9919-5f5ed8fd9ad6.PNG)
![2](https://user-images.githubusercontent.com/66705180/90037892-58b3d700-dc8a-11ea-886c-323f89ad2a8c.PNG)
![16](https://user-images.githubusercontent.com/66705180/90041530-06c18000-dc8f-11ea-9b0f-8c5833147a56.PNG)
![3](https://user-images.githubusercontent.com/66705180/90037893-58b3d700-dc8a-11ea-8a0f-99ceadb2cbfe.PNG)
![17](https://user-images.githubusercontent.com/66705180/90041533-075a1680-dc8f-11ea-8e75-866adbf61ee2.PNG)
![4](https://user-images.githubusercontent.com/66705180/90037895-594c6d80-dc8a-11ea-84c4-575e187cac87.PNG)
![5](https://user-images.githubusercontent.com/66705180/90037896-594c6d80-dc8a-11ea-87e6-e8771545bec0.PNG)
![6](https://user-images.githubusercontent.com/66705180/90037898-594c6d80-dc8a-11ea-82c0-24fde6b502cb.PNG)
![7](https://user-images.githubusercontent.com/66705180/90037899-59e50400-dc8a-11ea-8f2f-698198bd3981.PNG)
![8](https://user-images.githubusercontent.com/66705180/90037900-59e50400-dc8a-11ea-99eb-ec1ad0416631.PNG)
![9](https://user-images.githubusercontent.com/66705180/90044193-eabfdd80-dc92-11ea-9a0c-f0ba3a1ca048.PNG)
![10](https://user-images.githubusercontent.com/66705180/90037903-5a7d9a80-dc8a-11ea-8425-9e3421062d2c.PNG)
![11](https://user-images.githubusercontent.com/66705180/90040750-f1982180-dc8d-11ea-8bbb-b3ebd07392b7.jpeg)
![12](https://user-images.githubusercontent.com/66705180/90040753-f230b800-dc8d-11ea-9c34-8463a50463d9.jpeg)
![13](https://user-images.githubusercontent.com/66705180/90040754-f230b800-dc8d-11ea-9df6-46f1b30c5b02.PNG)
![14](https://user-images.githubusercontent.com/66705180/90040758-f2c94e80-dc8d-11ea-8b16-a371119ca65c.PNG)
![15](https://user-images.githubusercontent.com/66705180/90040759-f2c94e80-dc8d-11ea-99d3-0d9555fbde9e.PNG)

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

![MapaF1](https://user-images.githubusercontent.com/66378453/90641066-66231100-e1f6-11ea-9ac7-a4e9fd5cc356.PNG)
![MapaF2](https://user-images.githubusercontent.com/66378453/90641089-6d4a1f00-e1f6-11ea-82a3-70d439ff8217.PNG)
![MapaF3](https://user-images.githubusercontent.com/66378453/90641108-73400000-e1f6-11ea-8023-272ac77fb0f1.PNG)


# [Prototipo de alta fidelidad con navegabilidad](https://xd.adobe.com/view/a3df8e33-85aa-4482-a8f1-f630e5789ddf-f68c/?fullscreen)


