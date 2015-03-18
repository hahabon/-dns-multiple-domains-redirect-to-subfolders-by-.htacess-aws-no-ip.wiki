Welcome to the -dns-multiple-domains-redirect-to-subfolders-by-.htacess-aws-no-ip wiki!

How to use multiple dns to one vpc host.

Here is an example with free aws and no-ip.

The basic concept is to change httpd AllowOverride  All(on) and .htaccess rule to redirect subfolders.

@No-IP
dns1.bounceme.net
52.74.38.37 
dns2.bounceme.net
52.74.38.37

@aws
dns1 -> /var/www/html/dns1/
dns1 -> /var/www/html/dns2/

RewriteEngine On

#ADD TRAILING SLASH TO DIRECTORY IF NONE EXISTS
RewriteRule ^([^\.]+[^/])$ http://%{HTTP_HOST}/$1/ [L]

RewriteCond %{HTTP_HOST} ^(www.)?dns1.bounceme.net$ [NC]
RewriteCond %{REQUEST_URI} !dns1/ [NC]
RewriteRule ^(.*)$ /dns1/$1 [L]

RewriteCond %{HTTP_HOST} ^(www.)?dns2.bounceme.net$ [NC]
RewriteCond %{REQUEST_URI} !dns2/ [NC]
RewriteRule ^(.*)$ /dns2/$1 [L]
