# Install on a already running Linux / Unix

If you already has a running Linux system on a PC or a RaspberryPi you can install measureit as a additional service.  
The data cable driver you need is available since kernel version 2.6.30 so that every newer installation should work with it.
  
  
**You will need:**  
  
a webserver ( apache, lighttpd, nginx, etc )  
mysql database server ( version > 5 )  
php5  
git  
python and some python modules  
  
Known issues and solutions when you are running into problems during the setup you will find on the [help/faq page] (https://github.com/lalelunet/measureit/wiki/Help---FAQ) in the [wiki] (https://github.com/lalelunet/measureit/wiki)

  
All commands are done under the user root except the cloning from the measureit git repository. To get root do a:   
     sudo bash     
  
This will works on the most systems.

I use this path in the instructions. You had to fit it to your needs:  
  
/your/web/directory/  
  
You have a already running a server and the next few steps are ridiculous and are only used for warm up?  
If you want you can use my [copy/paste wiki] (http://71421.de).  
Be warned. It is not well documented.  
Here are the steps in short :)
* Use git to clone the repository  
* Point a new host in your webserver to the measureit/measureit_public_html directory  
* Create the measureit startup on boot  
* Insert the SQL from the install file into the database  
* Plug in the USB cable. Start measureit. Done
* :D  

## Details
   
* Use git to clone the repository 

On newer distributions git should be installed by default. 
To find out if you have git installed do a  
    which git     
  
If you get a answer like this git is installed: /usr/bin/git

You had to find out where you webserver directory is and which webserver you are using. 
The most images delivers Apache as webserver and there you will find the websites under /var/www 

You should change to the user that owns the web files. Find it out with:  

    ls -la /your/web/directory    
drwxr-xr-x 7 XXXXXX web 4096 Oct 11 08:03 measureit_public_html
  
    su - XXXXXX    
      
    cd /your/web/directory    
    mkdir measureit    
    git clone git://github.com/lalelunet/measureit.git    
    cd measureit    
    git status        
    
You should see something like:  
On branch master  
nothing to commit (working directory clean)  

If you do a ls -la:

-rwxr-xr-x 1 web web 1150 Oct  4 09:52 favicon.ico  
drwxr-xr-x 8 web web 4096 Oct 11 08:05 .git  
-rw-r--r-- 1 web web    6 Oct 11 08:03 .gitignore  
-rwxr-xr-x 1 web web 1596 Oct 11 08:03 index.html  
drwxr-xr-x 7 web web 4096 Oct 11 08:03 measureit_public_html  
drwxr-xr-x 4 web web 4096 Oct 11 17:52 measureit_system_files  
drwxr-xr-x 2 web web 4096 Oct  4 09:52 measureit.wiki  
-rw-r--r-- 1 web web 3307 Oct 11 08:03 README.md
  
Measureit is now installed.

Change back to user root with:  

    exit      
   
* Point a new host in your webserver to the /your/web/directory/measureit/measureit_public_html directory  
   
Dependent from your webserver this is different to do. You had to find out yourself how to do this. 
Please do not ask me how to set up and running a webserver ;)

You can place the measureit directory in a always existing and reachable directory where you can rech it like http://old.page/measureit/measureit_public_html but this is not recommented. 
If you do something like this make sure that the measureit_system_files is not reachable by web or protected with a password with f.e. htaccess  

 
* Create the mysql database  

You can use a already installed PhpMyAdmin or other installed software to install the database but I prefer the console way
  
    cd /your/web/directory/measureit/measureit_system_files/install/    
    cat createdb.sql | mysql -uroot -p     

You will be asked for the mysql root password
  
* Install python modules
  
The grabber script is written in python. Python and the necessary modules should be installed on the most linux operating systems. 
On Ubuntu I need to install the mysql module. 
On a Raspberry Pi you had to install the serial and the mysql module.  
  
    apt-get install python-mysqldb python-serial python-setuptools    
    easy_install twython    
    
If you get error messages from python about missing modules you had to install these. 
Modules used by measureit are:  
serial  
re  
MySQLdb  
datetime  
warnings  
time  
threading  
sys  
platform  
simplemail  
urllib2  
traceback  
os  
subprocess  

* Create the measureit startup on boot

To start / stop / restart the grabber from measureit you had to create a "startup service".  
There are several ways to run the grabber. I prefer the usage from [supervise/daemontools] (http://cr.yp.to/daemontools.html supervise home). It is a control daemon that will start the grabber on boot, control the grabber and restart the grabber if it is not running.

In the download are some user generated start / stop scripts.  
I did not test them. Maybe there is one that is matching your setup. You will find them in measureit_system_files/install

You can also start it manual on system start. Since version 113 the grabber is very stable and does not crash.

command to start manually

    /usr/bin/python /your/web/directory/measureit/measureit_system_files/python/data-input.py &    

install supervise/daemontools

    mkdir -p /package    
    chmod 1755 /package    
    cd /package    
    wget http://cr.yp.to/daemontools/daemontools-0.76.tar.gz    
    tar xvzf daemontools-0.76.tar.gz    
    cd admin/daemontools-0.76/src    

    perl -pi -le 's/extern int errno;/#include <errno.h>/' *.[hc]    

    cd ..    
    package/install    
    mkdir /etc/servers    

Copy the startup script to svc

    cd install     
    cp -R /your/web/directory/measureit/measureit_system_files/install/measureit /etc/servers/measureit    
    chmod +x /etc/servers/measureit/run    

    cd /service    
    ln -s ../etc/servers/measureit    


You are done!
Open your Browser an type in localhost. You can see the start page. Go to the tab Setup and change the data from the sensor or add additional sensors. Have a lot of fun :)

[AND NOW GO TO THE FAQ PAGE AND READ THE SECURITY PART. THIS IS IMPORTANT!       :)](https://github.com/lalelunet/measureit/wiki/Help---FAQ#security)

[Here you will find informations to set up your sensors and clamps and other useful informations how to use measureit](https://github.com/lalelunet/measureit/wiki/Usage---Setup-from-measureit)