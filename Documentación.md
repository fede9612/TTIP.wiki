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
En la carpeta de nuestro frontend correr el comando `npm run build`. Este comando nos generará una carpeta llamada build, dentro de esta carpeta se encontrará nuestra aplicación frontend compilada y optimizada para poner en producción.

#### 2) 
En nuestra carpeta de backend tendremos que crear una nueva carpeta llamada 'public' (No necesariamente se tiene que nombrar así). Adentro de la carpeta `public` pegaremos todos los archivos que tengamos en nuestra carpeta `build` del paso anterior. El motivo de hacer esto es para tener nuestra aplicación de frontend en una misma ubicación para deployar en Heroku sin inconvenientes.
Ahora debemos relacionar nuestro backend con dicho frontend, la forma de hacerlo es escribiendo el siguiente código `app.use(express.static("public"));` en nuestro server.js(o el nombre que tenga nuestro archivo de Express donde definimos las rutas).

#### 3)
En el archivo server.js en el que trabajamos en el paso anterior debemos definir una variable de entorno a la hora de exponer nuestro servidor de Express. Si nosotros tenemos expuesto el server en el puerto 8080, ejemplo: `app.listen(8080);`, agregaremos una variable de entorno llamada 'PORT' para que Heroku pueda utilizar dicha variable para exponer el servidor en el puerto que tenga disponible si no cuenta con el 8080 disponible. La linea de código quedaría escrita de la siguiente manera `app.listen(process.env.PORT || 8080);`.

#### 4)
En este proyecto se está usando como motor de base de datos MongoDB, dicha conexión la establezco en el archivo server.js en el backend y la URL de conexión se recibe por una variable de entorno `process.env.CONNECTIONMONGODB`. Definir una variable de entorno en este caso es útil para luego definirla en la configuración de Heroku y la conexión con nuestra base de datos sea exitosa.

#### 5)



