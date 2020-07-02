## que ofrezco(Que servicio brinda mi aplicación)
## como lo hice(que tecnología y frameworks utilice y demás por ejemplo S3, Google Maps, Travis, MongooDB nube, etc) 
## que herramientas de soporte utilice para el desarrollo y el deploy. Ejemplo github, travis, 

### Deploy en Heroku.

**Requisitos:** 
* Contar con una cuenta de Heroku
* Heroku-cl instalado en el Sistema Operativo

**Conceptos básicos:**
Esta aplicación cuenta con un backend y frontend por separado, al ser de este modo tendremos que realizar ciertos ajustes antes de deployar.
Lo que haremos a continuación es importar el build del frontend al backend para que podamos "subir" a Heroku nuestro backend y ya contendrá el frontend.

#### 1) 
En la carpeta de nuestro frontend correr el comando `npm run build`


