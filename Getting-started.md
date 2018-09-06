# How to set up a virtual mannhullet.no.

## Virtual host
mannhullet.no runs on a LAMP-stack (Linux, Apache, mySQL, PHP).  

Download Apache, mySQL and PHP or download a program that includes them, like WAMP and MAMP.  
\
Linux: they're already set up.  
Windows: [WAMP64](http://www.wampserver.com)  
MacOS: [MAMP](https://www.mamp.info)  

## Connect to the github repository
Go to the folder you want to save the project in with terminal/Git shell (windows) and write:\
`git clone https://github.com/mannhullet/mannhullet_no.git`

## Create database
### Get a mysql dump from the live database
Get log in information to one.com from Websjef. Once logged in, go to PHP & Database, and select the DB _mannhullet_no_main_.\
You're now in phpMyAdmin. Export all tables as SQL. Now, the next step is to dump these tables in the correct folder on your computer. ???CORRECT FYLL UT HERFRA (DUMP osv)??? This should be in the mysql\data\mannhullet_no folder in Wamp64 (Windows) or Mamp (MacOS).

### Create a new mysql-user
A new mysql-user is required. The first step is to log into mysql as the root user from the command prompt/terminal.\
Follow [these](https://www.a2hosting.com/kb/developer-corner/mysql/managing-mysql-databases-and-users-from-the-command-line) instructions, and create a new user with username. Asks other members what the username and password should be.

## Edit config files
Go to your apache folder (windows example: C:\wamp64\bin\apache\apache2.4.27\conf).\
Edit _httpd.conf_. uncomment this line:\
`Include conf/extra/httpd-vhosts.conf`

In the folder _extra_, add to the file _httpd-vhosts.conf_:
```
<VirtualHost *:80>
    ServerName mannhullet.local

    DocumentRoot "C:\wamp64\www\mannhullet_no\public"

    SetEnv APPLICATION_ENV "development"

    <Directory "C:\wamp64\www\mannhullet_no\public">
        DirectoryIndex index.php
	Allow from all
	AllowOverride All
    </Directory>
</VirtualHost>
```

## Add .htaccess files
### In root folder:
```
#AuthName "Mannhullet.no oppgraderes, kommer snart!"
#AuthType Basic
#AuthUserFile /customers/2/b/1/mannhullet.no/httpd.www/.htpasswd
#AuthGroupFile /dev/null
#require valid-user

RewriteEngine on
RewriteRule (.*) public/$1 [L]

#Rewrite everything to https
RewriteEngine On
RewriteCond %{HTTPS} !=on
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

### In public folder:
```
SetEnv APPLICATION_ENV development

RewriteEngine On
RewriteCond %{REQUEST_FILENAME} -s [OR]
RewriteCond %{REQUEST_FILENAME} -l [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^.*$ - [NC,L]
RewriteRule ^.*$ index.php [NC,L]
```
## Edit .ini files
In application/configs, copy the content in _enviroment.ini.dist_ to a new .ini file (you have to create), and call it _environment.ini_.\
P.S.! Make sure the new file is indeed a .ini file. We recommend making the new file in your text editor.\
Connect the .ini file to the local database by adding information under [production]. Ash other members of Webgruppen to get the correct data.

# Security
### .htaccess
Config file for the whole server.\
www.securityheaders.io <br/>
Rewrtite to HTTPS, internal redirect (307) with HSTS.\
Content Security Policy: upgrade-insecure-requests.
 