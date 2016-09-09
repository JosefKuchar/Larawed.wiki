Start line with # to make comment
`# This is comment`

To define file to be patched, start line with !
`!.htaccess`

If you want start line with !, use \
`\!EscapedLine`

Line of file
`RewriteEngine On`

Example:
`
!.htaccess
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule (.*)$ public/$1 [L]
</IfModule>

!public/.htaccess
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*[^/])$ /$1/ [L,R=301]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ /index.php [L]
`