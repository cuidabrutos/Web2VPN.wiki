Hello, My Name is Cuidabrutos, the creator of web2vpn, and to make your template you must have these files:
* **Main.php (Main Page)**
* **config.php (Configuration Of Theme Texts, Etc)**
* **authenticate.page.php (Page Of Authenticate Required)**
* **banned.page.php (Banned Person Page)**
* **framedForm.inc.php (Only Form Of VPN/Go)**
* **sslwarning.page.php (SSL Warning Page)**

In the config.php
* Themes can use "theme replacements". These are HTML tags of the format
* <!--[tag_name]--> in the template files. To automatically replace
* these placeholders with other text, use the $themeReplace array.
*  e.g.
* <!--[tag_name]--> will be replaced with the value of $themeReplace['tag_name']