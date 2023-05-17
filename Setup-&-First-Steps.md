# Setup

1. Download a [release](https://github.com/nekocari/miniTCG/releases) (preferably the latest)
2. Create a new mysql database   
you can use an existing one, but you might run into problems if table names are already being used
3. Open `config/constants.php`  
Update it with your database information. Also do not forget set up your languages and default timezone.
4. Upload all files onto your webserver via FTP
5. Open `\setup\setup.php` in your browser  
and follow the instructions to create the database tables and default entries, as well as your admin account.
6. delete the setup folder  
This is important!
7. Customize the application  
Login to the application using your new account and head to `administration` first, to customize the app. See "First Steps" for details.

# First Steps
TBA