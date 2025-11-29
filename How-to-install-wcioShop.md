# Installation Instructions

## 1. Download or Upload the Application Files
1. Obtain the application package (ZIP, Git repository, or installer).
2. Upload or extract the files into your web server directory, for example:
   - `/var/www/html/yourapp/` (Linux/Apache)
   - `public_html/yourapp/` (cPanel hosting)

---

## 2. Create a MySQL Database
1. Log in to your hosting control panel or MySQL client.
2. Create a new database.
3. Create a database user and assign **ALL PRIVILEGES** to it.
4. Take note of:
   - **Database name**
   - **Database user**
   - **Database password**
   - **Host** (usually `localhost`)
   - **Port** (`3306` by default)

---

## 3. Edit the Configuration File
Create a file called private.ini and place it outside your app directory: 
- `/var/www/` (Linux/Apache)
   - `/` 

Open the configuration file (private.ini) located outside your app directory and update it with your database credentials:

```ini
[database_connection]
dbname = your_database_name
dbhost = localhost
dbuser = your_database_user
dbpass = your_password
dbport = 3306
dbprefix = wcioshop_
