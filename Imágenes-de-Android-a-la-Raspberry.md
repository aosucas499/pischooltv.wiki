Yo utilizo la aplicación [X-plore](https://play.google.com/store/apps/details?id=com.lonelycatgames.Xplore&hl=es_419&gl=ES). Este es el proceso a seguir:

1. Instalamos la aplicación desde la "play store". (En iphone es de pago, aunque siempre podemos buscar alguna gratuita con soporte SAMBA)

![](https://user-images.githubusercontent.com/72696244/117055533-8874a480-ad1b-11eb-8214-b43e57628612.jpg)

2. Primero explicaremos que esta aplicación funciona de una manera muy diferente a lo que suelen hacerlo estas aplicaciones Android. Nos tenemos que imaginar que tiene dos ventanas, para poder copiar entre dispositivos o carpetas. Para pasar de una ventana a otra tenemos que pulsar en el dispositivo abierto en la otra ventana, está situado casi en la parte superior derecha.

En la aplicación tenemos diferentes secciones: almacenamiento interno, lan, ftp, almacenamiento web, ssh...

Abrimos la aplicación y estando conectados en la misma red WIFI de la raspberry, procedemos a buscarla. Por ejemplo en el lado derecho de la aplicación, pulsamos en la sección "LAN" y en el apartado "añadir servidor". En unos segundos aparecerá una dirección IP que será nuestra Raspberry Pi.

![](https://user-images.githubusercontent.com/72696244/117055532-8874a480-ad1b-11eb-9f1e-078f96a9dcea.jpg)

Dejamos el dedo pulsado en ese nuevo elemento que ha aparecido y procedemos a configurarlo pulsando en "añadir servidor"

![](https://user-images.githubusercontent.com/72696244/117055530-87dc0e00-ad1b-11eb-9120-d871b26b5e5a.jpg)

Como observarás en el cuadro de diálogo tenemos que introducir alguna información para conectarnos a la raspberry pi:
- Etiqueta: el nombre que le vamos a dar a nuestra Raspberry Pi. Ej: Pi colegio
- Servidor:  es la ip de la raspberry, como la ha detectado no hace falta cambiarla.
- Ruta: la dejamos en blanco.
- Nombre de usuario: pi
- Contraseña: la contraseña que pusimos para SAMBA, que nos pidió la terminal, cuando instalamos el script "./pischooltv"

![](https://user-images.githubusercontent.com/72696244/117055521-86124a80-ad1b-11eb-8f56-b1168f4d6109.jpg)

3. Pulsamos para cambiar a la ventana de la izquierda y pulsamos en "almacenamiento interno compartido", que es la memoria del teléfono móvil y buscamos las  imágenes que queremos copiar en la raspberry. Recuerda que no debemos copiar carpetas, solo imágenes.

![](https://user-images.githubusercontent.com/72696244/117055527-87dc0e00-ad1b-11eb-837f-1b9912b7a85c.jpg)

Si las hicimos con la cámara, estarán en una carpeta llamada "Camera" o "DCIM". A continuación seleccionamos las imágenes una a una pulsando en el tick naranja para que las seleccione.

![](https://user-images.githubusercontent.com/72696244/117055524-87437780-ad1b-11eb-8cfa-11231c9cef27.jpg)

4. Volvemos a la ventana de la derecha, donde estaba nuestra raspberry y pulsamos sobre ella. Seguramente se nos abrirán un par de carpetas, pulsamos en "Pictures".

5. Volvemos a la ventana de la izquierda, donde estaba nuestro teléfono con las imágenes seleccionadas  y pulsamos en el icono "copiar" de la derecha que se habrá activado y comenzará la copia de imágenes a la carpeta "Pictures" de nuestra raspberry.

Ya con las imágenes en esa carpeta concreta, el servicio que se ejecuta cada día a una hora específica, mostrará las imágenes que encuentre en esa carpeta al estilo presentación, hasta que a otra hora determinada, lo para y ejecute el control de presencia de Séneca.







