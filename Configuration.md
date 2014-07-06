Now that TemPIC is available at `tempic.example.com`, we need to configure it,  
as you may have probably found out by now.  

First, we visit the /web directory:  
`cd /home/tempic/TemPIC/web`  
Then we copy the configuration template:  
`cp config.default.php config.php`  

---

After that, edit `config.php`:  

`$URL_BASE        = 'http://example.com/tempic';`  
TemPIC will use that URL for multiple things, including the generation of links.  
Set it to the URL that TemPIC is available at.  

`$PATH_UPLOAD     = 'upload';`  
Where TemPIC will save uploaded files in, relative to /web.  
It will appear in the generated links.  
The default value works fine, if you decide to change it, make sure to create the  
directory and assign correct permissions.  

`$DISALLOWED_EXTS = array('php', 'html', 'htm');`  
Here you can disallow files with the specified extensions.  
Since we didn't set up any rules for those types, we should make sure we  
don't accidentally run arbitary PHP scripts or anything comparable to that.  
**You should, however, take additional steps to prevent that!**  

`$SIZE_LIMIT      = 20e6;`  
The maximum file size allowed, used in serverside and clientside pre-upload checks.  
This is `20e6` (`20000000`) bytes / 20 megabytes by default.  
Note that this might be limited by other things as well, so if you experience  
any odd behaviour related to filesize, check your webserver configuration and your `php.ini`!  

```
$LIFETIMES       = array(
                '30m' => array('name' => '30 Minutes', 'time' => 30),
                '1h'  => array('name' => '1 Hour',     'time' => 60),
                '2h'  => array('name' => '2 Hours',    'time' => 2*60),
                '4h'  => array('name' => '4 Hours',    'time' => 4*60),
                '10h' => array('name' => '10 Hours',   'time' => 10*60),
                '1d'  => array('name' => '1 Day',      'time' => 24*60),
                '3d'  => array('name' => '3 Days',     'time' => 3*24*60),
        );
```
Here you can configure what file lifetimes are offered to users.  
The indices (`30m`, `1h` etc.) are directory names and are going to appear in the generated links.  
`name` specifies actual entries in the file lifetime selection drop-down box.  
`time` is the time in minutes that the file will be available after uploading.  