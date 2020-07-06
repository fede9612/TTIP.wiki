## que ofrezco(Que servicio brinda mi aplicación)
## como lo hice(que tecnología y frameworks utilice y demás por ejemplo S3, Google Maps, Travis, MongooDB nube, etc) 
## que herramientas de soporte utilice para el desarrollo y el deploy. Ejemplo github, travis, 

### Deploy en Heroku.

**Requisitos:** 
* Contar con una cuenta de Heroku
* Heroku-cli instalado en el Sistema Operativo

**Conceptos básicos:**
Esta aplicación cuenta con un backend y frontend por separado, al ser de este modo tendremos que realizar una aplicación Heroku tanto para el backend como para el frontend para poder desplegar nuestra aplicación en distintas URL para luego ser indexado el backend por nuestro frontend y el frontend por el navegador web.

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

#### 2) 
En nuestra carpeta de backend tendremos que crear una nueva carpeta llamada 'public' (No necesariamente se tiene que nombrar así). Adentro de la carpeta `public` pegaremos todos los archivos que tengamos en nuestra carpeta `build` del paso anterior. El motivo de hacer esto es para tener nuestra aplicación de frontend en una misma ubicación para deployar en Heroku sin inconvenientes.
Ahora debemos relacionar nuestro backend con dicho frontend, la forma de hacerlo es escribiendo el siguiente código `app.use(express.static("public"));` en nuestro server.js(o el nombre que tenga nuestro archivo de Express donde definimos las rutas).

#### 3)
En el archivo server.js en el que trabajamos en el paso anterior debemos definir una variable de entorno a la hora de exponer nuestro servidor de Express. Si nosotros tenemos expuesto el server en el puerto 8080, ejemplo: `app.listen(8080);`, agregaremos una variable de entorno llamada 'PORT' para que Heroku pueda utilizar dicha variable para exponer el servidor en el puerto que tenga disponible si no cuenta con el 8080 disponible. La linea de código quedaría escrita de la siguiente manera `app.listen(process.env.PORT || 8080);`.

#### 4)
En este proyecto se está usando como motor de base de datos MongoDB, dicha conexión la establezco en el archivo server.js en el backend y la URL de conexión se recibe por una variable de entorno `process.env.CONNECTIONMONGODB`. Definir una variable de entorno en este caso es útil para luego definirla en la configuración de Heroku y la conexión con nuestra base de datos sea exitosa.

#### 5)
Existe 3 formas de deployar la aplicación en Heroku. a través de Heroku-cli, Github o Docker.
En este caso lo haremos con el metodo Heroku-cli. Para este método necesitamos tener instalados en el sistema operativo Heroku-cli, una vez instalados nos dirigimos a nuestra aplicación de backend y por consola ejecutamos el siguiente código `heroku login` para logueamos con nuestro usuario. 

Una vez logueados necesitamos crear una un repositorio local de Git y una "aplicación" en Heroku para almacenar nuestra aplicación, ejecutamos `heroku create nombre-aplicación`. En este paso nos puede dar un error si el nombre de la aplicación ya existe en Heroku.

Por último agregamos el repositorio de git que Heroku haya creado en el paso anterior de la siguiente manera `heroku git:remote -a nombre-aplicación`. Por último nos queda hacer `git add .` y `git commit -m "Deploy aplication"` para subir todo a nuestro repositorio de Heroku y al pushearlo a la rama master automáticamente se hará el deploy, ejecutamos `git push heroku master`. Al ejecutar este último comando nos dará la URL en la cual se almacena nuestra aplicación para acceder a ella.

#### 6) 
Por último nos queda definir las variables de entorno. Nos dirigimos a la página de Heroku, entramos a la aplicación que tiene el nombre que definimos anteriormente por consola y nos vamos a la parte de configuraciones, aquí encontraremos un apartado que se llama Config Vars en donde podremos escribir las variables por Clave, Valor. Por ejemplo si nuestra variable de entorno era `process.env.CONNECTIONMONGODB`, nuestra clave será **CONNECTIONMONGODB** y el valor el String de conexión a nuestra base de datos.



