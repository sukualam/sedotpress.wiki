Welcome to the sedotpress wiki!



if the blog in sub directory, you need to edit htaccess

this is correct htaccess for sub-directory "blog"


`RewriteEngine On`

`RewriteBase /blog/`

`RewriteRule ^index.php$ - [L]`

`RewriteCond %{REQUEST_FILENAME} !-f`

`RewriteCond %{REQUEST_FILENAME} !-d`

`RewriteRule . /blog/index.php [L]`

example: http://edwin799.my.id/blog/backstage
