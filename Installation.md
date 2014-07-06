Installing TemPIC is easy.

First, install the required packages:  
A webserver (for example, nginx) and PHP.  
If you plan to stay up-to-date with TemPIC I recommend installing git as well.
For the cleanup script you'll need a command-line interpreter for PHP(5)  
\- if your system separates those into different packages make sure to get the neccessary ones.  
(You might see something like a `php5-cli` package available, which is what we need.)  

You can typically check this by running `php` in the shell, `php -a` typically starts a command line interpreter.  
If that's the case then we're doing great!  

Next, you might want to create a new user that is going to handle the cleanup job.  
`adduser tempic`  
Depending on your setup you might want to add that user to the user group that your webserver  
runs in, so the cleanup script can remove user-uploaded files without any permission errors.  
That group differs from system to system, I've seen names like `www`, `www-data`, `apache2` and others,  
so make sure you choose the correct one for your configuration.  
`usermod -aG www-data tempic`

Next, login and we should be in an empty home directory at `/home/tempic`.  
Now let's download tempic:  
`git clone https://github.com/PotcFdk/TemPIC`  
TemPIC should now be installed in `/home/tempic/TemPIC` - great!