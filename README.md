# TALLER 1 INGENIERIA DE SOFTWARE, SISTEMA DE CHAT (BACKEND)

Este sistema utiliza Javascript como lenguaje de programacion y Node.js como entorno de ejecucion.

Este sistema esta pensado para funcionar con una base de datos MySQL

El sistema requiere las siguientes dependencias:
npm install express mysql2 bcryptjs jsonwebtoken dotenv cors
npm install --save-dev nodemon
npm install cors
npm install socket.io

IMPORTANTE: Antes de iniciar el codigo asegurarse de crear un archivo .env con los siguientes parametros

PORT=3000               
DB_HOST=localhost       
DB_USER=root            
DB_PASSWORD=root        
DB_NAME=taller1         
JWT_SECRET=clave_super_secreta

Nota: los valores de cada parametro va a depender de su propia base de datos, este es un mero ejemplo con valores estandar.


para iniciar el sistema (de forma local) siga los siguientes pasos:

1.- iniciar el codigo (usando "npm run dev") en la terminal del codigo
2.- al terminar, iniciara el servidor del (backend) y se alojara en http://localhost:3000, este a la vez intentara conectarse a su base de datos, en caso de exito tendra un mensaje de confirmacion, en caso de fracaso, un error al conectar a MySQL.

posterior a esto ya podra encencer el Frontend o ClienteMovil y estaran funcionando (conectados a la base de datos de su computadora)
