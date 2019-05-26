**1. Creación de la BBDD y asignación de permisos**
* **1.1** Ingresamos a mysql por consola a través del comando:  
`sudo mysql -u root -p`
* **1.2** Creamos la base de datos con el comando:  
`CREATE DATABASE TuForoNet_DB;`
* **1.3** Creamos el usuario encargado de la gestión de la BBDD:  
`CREATE USER '6Q2R&3K5H!'@'localhost' IDENTIFIED BY 'SiOFTrGB%@LP';`
* **1.4** Nos situamos en la BBDD:  
`USE TuForoNet_DB;`
* **1.5** Asignamos los permisos pertinentes al usuario:  
`GRANT ALL PRIVILEGES ON TuForoNet_DB.* TO '6Q2R&3K5H!'@'localhost';`

***

**2. Clonación del repositorio**
  * `git clone https://github.com/Dencina1996/TuForo.Net.git`

***

**3. Copia del fichero .env**
  * `cp .env.example .env`

***

**4. Ajustes el fichero .env**
  * `DB_DATABASE=TuForoNet_DB`  
  * `DB_USERNAME=6Q2R&3K5H!`  
  * `DB_PASSWORD=SiOFTrGB%@LP`

***

**5. Instalación de Composer**
  * `composer install`

***

**6. Generación de la App Key**
  * `php artisan key:generate`

***

**7. Migración de la base de datos**
  * `php artisan migrate`

***

**8. Ejecución del Seeder**
  * `php artisan db:seed`

***

**9. Creación de enlace a la carpeta de recursos**
  * `php artisan storage:link`

***

**10. Ponemos el servidor en marcha**
  * `php artisan serve`