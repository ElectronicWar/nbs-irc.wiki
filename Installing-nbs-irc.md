# How to install nbs-irc

* Download the nbs-irc .zip file;

![Imgur](http://imgur.com/mBcRDYO.jpg)

* In Windows Explorer browse to the location you downloaded the previous file and launch powershell by typing `powershell`in the address bar and hit [Enter];

![Imgur](http://i.imgur.com/isNOOfi.png)

* Use powershell to extract the archive to your %appdata% folder, by typing `expand-archive .\nbs-irc-master.zip $env:appdata` and hit [Enter];

![Imgur](http://i.imgur.com/guTKTHF.png)

* Right-click your desktop and select New Shortcut. Locate your mIRC.exe in %programfiles% and add the parameter `-r%appdata%\nbs-irc-master`

![Imgur](http://i.imgur.com/vkuBdXv.png)

* Click Next and give the shortcut the name `nbs-irc` and hit Finish;
* Right-click the shortcut and select Properties;
* Change the Start-in location to `%appdata%\nbs-irc-master` and click OK;

![Imgur](http://i.imgur.com/aFU5SAx.png)

* Launch nbs-irc by double-clicking the shortcut! 

