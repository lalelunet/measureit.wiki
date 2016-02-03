Measureit runs on a Raspberry Pi without problems.  
I recommend the usage from a pre configured iso image where all software is installed.  

The setup is lightweight, very fast and did not need much system resources so you can do additional things with your pi.

Just download and copy it on the SD-Card. All services runs with system start.  
The measureit iso requires a 4 GB SD-Card but more space is always good :)  

Measureit support IPV6 from scratch. The webserver answers request for IPV4 and IPV6 too. 
 
  
It is based on the [Raspbian image] (http://www.raspberrypi.org/downloads)  
Software that was additionally installed on the original image:  

php5-fpm  
nginx  
mysql / mariadb  
samba  
daemontools   
  
If you are interested how the setup is done in detail you can take a look at [my copy & paste wiki](http://81624.de/wiki). *Be warned*. It is not well documented and you should at least know how to use a text editor on the console. In this example vim ;)  
  
php5-fpm and nginx, database and measureit are controlled with supervise.
  
  
The username and the password from the image is the default one from the raspian image.

User: pi  
Pass: raspberry  
  
The database root password is: raspberry
  
The directory from measureit you can reach per samba share.

/web  
/web/measureit/measureit_public_html - web server directory  
/web/measureit/measureit_system_files - private files f.e. the data grabber  
  
The username is web and the password is raspberry  
  
You can reach the Raspberry Pi with 2 pre configured ip adresses and with the ip you get from dhcp
  
**Until version 116**  
10.0.0.99 with the gateway 10.0.0.1  
192.168.0.99 with the gateway 192.168.0.1  
  
**Since version 117**  
10.0.0.102 with the gateway 10.0.0.1  
192.168.0.102 with the gateway 192.168.0.1  
  
**Since version 118**  
10.0.0.102 with the gateway 10.0.0.1  
192.168.0.102 with the gateway 192.168.0.1  
fe80::ba27:ebff:fe00:102/64 (not sure that this will work in all networks)  
fe80::ba27:ebff:fe00:804d/64 (not sure that this will work in all networks)

The image is working with the PI version 1 and 2. 
 
[Here you will find informations how to flash the image](http://elinux.org/RPi_Easy_SD_Card_Setup)  
[To enlarge your image if you have a SD-Card > 4GB take a look here] (http://elinux.org/RPi_Resize_Flash_Partitions)  
  
Meanwhile the resizing from the partition can be done with the raspy-config program too.
  
The download is to big to hosting it on github.  
So I share it with a download service. Warning. It uses flash :(  
  
If you know an other one where big files are no problem please let me know 
 
To get your installation to the latest version online you can use [git](https://github.com/lalelunet/measureit/wiki/Help---FAQ#how-do-i-update-my-measureit-installation).
  
Feedback welcome :)  
  
**Ahhh. By the way: If you plan to do a apt-get upgrade on the image please answer with NO if you will be asked if the config file from php and nginx should be replaced with the distribution version or your nice image is broken ;)**  
  
Version 119  
https://github.com/lalelunet/measureit/releases/tag/v119  
2016-02-02-raspian-measureit-119-2gb.zip 564,1 MB  
https://mega.nz/#!HQsQVKyL!mD2TaYREJwHYMAbHEo5VEAuzINhlbsjIX6gDGX8_tj8


  
Version 118  
2015-04-19-raspbian-measureit-118-4gb.zip 1.49 GB  
https://mega.co.nz/#!uN8g2KLY!WpsqCf5btR6YOWhP_HKS45cwDAPT8D5EQikfm7NMBV4
  
  
Version 117  
2014-10-05-wheezy-raspbian-measureit-117-4gb.img.zip 1.30 GB  
https://mega.co.nz/#!LQMViKwR!Ouy1deDvd6kd8Z3foh0tLyV20cvcF4qWSvCWt8mTiNU  


