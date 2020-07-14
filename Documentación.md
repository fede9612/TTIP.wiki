## que ofrezco(Que servicio brinda mi aplicación)
## como lo hice(que tecnología y frameworks utilice y demás por ejemplo S3, Google Maps, Travis, MongooDB nube, etc) 

### Alias de empresa

El alias de empresa es el dominio que tiene una empresa. Cuando en el navegador se busque link.com/empresa/pepita, el alias de una empresa en este caso es pepita. Este alias es única entre todas las empresas, se escribe en minúsculas y sin espacios(esto se chequea desde frontend donde se carga dicha alias).

### Integración con Mercadopago.

**Conceptos básicos:**
Esta aplicación cuenta con un Marketplace de Mercadopago. Un markateplace es una tienda en donde nosotros tenemos vendedores, estos vendedores son los usuarios de nuestra página, ellos configuran su cuenta de mercadopago en nuestra página otorgándonos ciertos permisos y convirtiéndose en nuestros vendedores, de este modo cuando se reciba un pago para el usuario "x" primero el pago pasara por nuestro marketplace por si queremos cobrar alguna comisión para luego depositar el dinero al usuario "x".


**Poner en productivo:**
Para poner en productivo Mercadopago tendremos que brindar algunos datos que nos solicita para habilitar nuestras credenciales en producción, para más información entre [Aquí](https://www.mercadopago.com.ar/developers/es/guides/faqs/credentials/).


## que herramientas de soporte utilice para el desarrollo y el deploy. Ejemplo github, travis, 

### Deploy en Heroku.

**Requisitos:** 
* Contar con una cuenta de Heroku
* Heroku-cli instalado en el Sistema Operativo

**Conceptos básicos:**
Esta aplicación cuenta con un backend y frontend por separado, al ser de este modo tendremos que realizar una aplicación Heroku tanto para el backend como para el frontend para poder desplegar nuestra aplicación en distintas URL para luego ser indexado el backend por nuestro frontend y el frontend por el navegador web.

**Frontend**
#### 1) 
En la carpeta de nuestro frontend debemos correr el comando `npm run build`. Este comando nos generará una carpeta llamada build, dentro de esta se encontrará nuestra aplicación frontend compilada y optimizada para poner en producción. El comando `npm run build` se configura en el archivo package.json, en mi caso al ejecutar el build va a leer variables de entorno del archivo .env.production como se ve a continuación "build": "env-cmd -f .env.production react-scripts build". El framework env-cmd nos ayuda a leer las variables de entorno de nuestro frontend.

#### 2)
Debemos agregar en nuestra carpeta de fontend un archivo server.js al igual como tenemos en backend para mostrar nuestras páginas al recibir solicitudes de las URL. Dicho archivo debe tener Express instalado al igual que en backend. El archivo se verá así:
```javascript
const express = require('express');
var cors = require('cors');
const app = express();
const path = require('path');
const port = process.env.PORT || 3001

app.use(cors());
app.use('/', express.static(path.join(__dirname, 'build')));
app.get('*', (req, res) => {
    res.sendFile(path.resolve(__dirname, 'build', 'index.html'));
  });

app.listen(port, () => console.log("Listening on Port", port));`
```
#### 3)
Existe 3 formas de deployar la aplicación en Heroku. a través de Heroku-cli, Github o Docker.
En este caso lo haremos con el metodo Heroku-cli. Para este método necesitamos tener instalados en el sistema operativo Heroku-cli, una vez instalados nos dirigimos a nuestra aplicación de frontend y por consola ejecutamos el siguiente código `heroku login` para logueamos con nuestro usuario.

Una vez logueados necesitamos crear una un repositorio local de Git y una "aplicación" en Heroku para almacenar nuestra aplicación, ejecutamos `heroku create nombre-aplicación`. En este paso nos puede dar un error si el nombre de la aplicación ya existe en Heroku.

Por último agregamos el repositorio de git que Heroku haya creado en el paso anterior de la siguiente manera `heroku git:remote -a nombre-aplicación`. Por último nos queda hacer `git add .` y `git commit -m "Deploy aplication"` para subir todo a nuestro repositorio de Heroku y al pushearlo a la rama master automáticamente se hará el deploy, ejecutamos `git push heroku master`. Al ejecutar este último comando nos dará la URL en la cual se almacena nuestra aplicación para acceder a ella y ya podremos ver nuestro frontend funcionando.

**Backend**
#### 4) 
En el archivo server.js de nuestro backend debemos definir una variable de entorno a la hora de exponer nuestro servidor de Express. Si nosotros tenemos expuesto el server en el puerto 8080, ejemplo: `app.listen(8080);`, agregaremos una variable de entorno llamada 'PORT' para que Heroku pueda utilizar dicha variable para exponer el servidor en el puerto que tenga disponible si no cuenta con el 8080 disponible. La linea de código quedaría escrita de la siguiente manera: 
```javascript
app.listen(process.env.PORT || 8080);
```

#### 4)
En este proyecto se está usando como motor de base de datos MongoDB, dicha conexión la establezco en el archivo server.js y la URL de conexión se recibe por una variable de entorno `process.env.CONNECTIONMONGODB`. Definir una variable de entorno en este caso es útil para ocultar nuestra conexión a la base de datos y no tener problemas de seguridad al respecto. Para ello debemos definir las variables de entorno en nuestro panel en la página de Heroku, seleccionamos nuestra aplicación, nos dirigimos a configuración y buscamos la sección de variables de entorno, aquí definiremos nuestra `CONNECTIONMONGODB` con String de conexión.

#### 5)
Repetir el paso 3) pero en la carpeta de backend.




