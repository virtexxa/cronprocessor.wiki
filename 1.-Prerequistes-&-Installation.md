# Prerequistes

* A server with Apache or any other webserver
* A mysql database server

# Installation

Checkout the repository to a directory of the document root of your webserver. This directory must be enabled for execute perl scripts.

Example for an apache config:

    <Directory /var/www/html/cronprocessor>
        Options -Indexes +ExecCGI
        SetHandler cgi-script
    </Directory>
 

After you checked out the repository on your server where you want to run the cron processor, create a database on your mysql server and create the database structure first:

`mysql -u <usernam> -p < ./cron.sql`

Then go to `./inc/` and move `config.dist` to `config` and configure the database variables.

Now open

`./inc/settings.pm`

and configure the parameters in the config section you see.

Point your browser to 

https://<your_domain>/<your_install_directory>/cron_viewer

and you should see the Cronjobs web interface. Currently there are no jobs in there. 
Proceed with the configuration




