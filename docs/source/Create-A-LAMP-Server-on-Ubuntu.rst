Create A LAMP Server on Ubuntu 22.04 LTS Jammy Jellyfish
========================================================

A LAMP stack is a combination of four major components to develop a web application that are; An OS, a web server, a database and a scripting language to communicate with the database. These four combined called as a stack. In a LAMP stack the OS is Linux, web server is Apache, database is MySQL and the scripting language used is PHP.

**(Pro Tip: If you run sudo -i, it will give you root access and you can skip writing sudo every time.)**


Step 1: Install Apache
______________________

* Update the system and install the web server Apache.

``sudo apt-get update``

* Then install the Apache Web Server. 

``sudo apt install apache2``

* check the web server in the applications list

``sudo ufw app list``

You will see a list of Available Applications:
	| Apache
	| Apache Full
	| Apache Secure
	| CUPS

Here, **UFW** stands for Uncomplicated Firewall
	| **Apache:** port 80 (normal, unencrypted web traffic).
	| **Apache Full:** both port 80 (normal, unencrypted web traffic) and port 443 (TLS/SSL encrypted traffic).
	| **Apache Secure:** only port 443 (TLS/SSL encrypted traffic).
	| **CUPS** is just a printing system for Unix-like OS. 

Since, we don’t yet have a TLS/SSL certificate configured to allow for HTTPS traffic, so its best to allow traffic on port 80 now. To do so write the following command.

.. note:: If you don’t have openssh already then you need to install it too.

``sudo apt install openssh-server``

* then enable ssh, and check in the app list.

``sudo systemctl enable --now ssh``

Now the list of Available Application will show the OpenSSH as well.

* We'll then enable the firewall for Apache, so that the firewall doesnot block Apache connections. 

``sudo ufw allow in "Apache"``

Use ``sudo ufw status`` to check if the Apache has been allowed through the firewall.

I recommend to also allow openssh, http, and https to avoid any errors.

If you can see the apache and apache(v6) allowed in the status, your server is setup and you should be able check it by typing your ip address in your web browser. or you can also check through the loopback address i.e. 127.0.0.1

The Apache Default Page should be displayed upon doing so. 

Step 2: Install MySQL
_____________________

* Now, we need to have a database system to manage data for our site. For that, we will install MySql.

``sudo apt install mysql-server -y``

**-y** is the flag that is the yes automatically when it asks for the confirmation. 

Now, MySql is installed and can be accessed without a password using the root user:

``sudo mysql -u root``

However, this is not a very good practice and is extremely unsecure. It is very important to lock access to the database with a strong, unique password. To set up a password, we can run a simple security script:

``sudo mysql_secure_installation``

This will give a prompt about **VALIDATE PASSWORD**. Validate Password is a validation plugin that sets the condition for a strong password, for example, A strong password must contain 8 characters, a capital letter, a small letter, a number and a special character. That is the level 2 validation. If you wish to select the validation of passwords, you can press "Y" to continue. Or, you can press anything to continue without enabling. For the rest of the questions, press Y and continue. 

Step 3: Install PHP
___________________

Now, we need to install php and a few packages that will be needed for the LAMP stack, that are php-mysql, libapache2-mod-php to communicate with the MySQL database and to enable Apache to handle PHP files, respectively. 

``sudo apt install php libapache2-mod-php php-mysql``

to check the installation:

``php -v``

STEPS TO CREATE A VIRTUAL HOST
______________________________


We have successfully installed the LAMP stack on local host. To verify that we will be creating a very simplt html page. For that, we will create a virtual host. Apache on Ubuntu 22.04 has one virtual host enabled by default that is configured to serve documents from the /var/www/html directory. it works only for a single site so instead of modifying /var/www/html, we’ll create a new directory named as the domain name. 

**Step 1: Create a directory**

``sudo mkdir /var/www/domain_name``

**Step 2: Assign the ownership**

``sudo chown -R $USER:$USER /var/www/domain_name``

**Step 3: Create a new configuration file in apache2 sites-available directory.**

``sudo nano /etc/apache2/sites-available/domain_name.conf``

then write following script in the configuration file

.. code-block:: apache

   <VirtualHost *:80>
       ServerName domain_name
       ServerAlias www.domain_name
       ServerAdmin webmaster@localhost
       DocumentRoot /var/www/domain_name
       ErrorLog ${APACHE_LOG_DIR}/error.log
       CustomLog ${APACHE_LOG_DIR}/access.log combined
   </VirtualHost>

**Step 4: enable your virtual host file and disable the default file.**

| ``sudo a2ensite domain_name`` --> To enable the virtual host file. 
| ``sudo a2dissite 000-default`` --> to disable the default configuration file. 

**Step 5: check for syntax errors by configtest and then reload the apache**

| ``sudo apache2ctl configtest``
| ``sudo systemctl reload apache2``

**Step 6: Create a test html page.**

Now your website is active but the web root is still empty. so we create an index.html file to test that the virtual host is working.

``nano /var/www/domain_name/index.html``

.. code-block:: html

   <html>
     <head>
       <title>domain_name website</title>
     </head>
     <body>
       <h1>Hello World!</h1>
       <p>This is the landing page of <strong>your_domain</strong>.</p>
     </body>
   </html>

save and close the file and then again check your ip in your browser, now it should display the html page that you made.

Some Important Stuff
____________________

Directory Index
_______________

With the default **DirectoryIndex** settings on Apache, a file named *index.html* will always take precedence over an *index.php* file. This is useful for setting up maintenance pages in PHP applications, by creating a temporary *index.html* file containing an informative message to visitors. Because this page will take precedence over the *index.php* page, it will then become the landing page for the application. Once maintenance is over, the *index.html* is renamed or removed from the document root, bringing back the regular application page.

If you want to change this behavior, you’ll need to edit the ``/etc/apache2/mods-enabled/dir.conf`` file and modify the order in which the *index.php* file is listed within the **DirectoryIndex** directive:

``sudo nano /etc/apache2/mods-enabled/dir.conf``

Then move index.php from the end of the list to right after the DirectoryIndex. After that, save and close the file and then reload the apache.

``sudo systemctl reload apache2``

Testing PHP Processing on your Web Server
_________________________________________

Create a PHP info page to test if Apache is able to handle the process requests for PHP files.

Create a new file named info.php

``nano /var/www/domain_name/info.php``

then write the following script

.. code-block::

	<?php
	phpinfo();

after saving and closing the file, go to web browser and check the php details. 

.. _a link: http://your_ip/info.php

Conclusion
__________

We have created a LAMP (Linux, Apache, MySQL and PHP) server in our ubuntu 22.04, using simple explanation. This is the perfect stack to use on a cloud server to host your website. It can be integrated with **Nginx** to work as a reverse proxy. I will be covering that topic soon. 

*Thank You!*
