> http://www.bonusbits.com/main/HowTo:Install_Rubymine_on_Ubuntu  
> https://www.jetbrains.com/ruby/quickstart/  --quick start of Rubymine  

**Download RubyMine** 

http://www.jetbrains.com/ruby/download/  

**Create Destination Folder**  

Create the following directory excluding a version to make it easier to upgrade etc. /opt/Rubymine.  
sudo mkdir -p /opt/Rubymine  

**Extract Archive**  

sudo tar -zxvf RubyMine-6.0.tar.gz --strip-components 1 -C /opt/RubyMine  
Change file structure ownership to root recursively.  
sudo chown -R root:root /opt/RubyMine  

**Run RubyMine**  

Sudo the first time run so the appropriate permissions are available to create the desktop configuration file etc.  
sudo /opt/RubyMine/bin/rubymine.sh  
If applicable Import Settings | Enter License Key  
Accept Terms  

**Launcher File**  

If Rubymine was launched prior to renaming the directory, then you may need to tweak the Unity desktop config file.  
sudo vim /usr/share/applications/jetbrains-rubymine.desktop  
Example  
```
[Desktop Entry]
Version=1.0
Type=Application
Name=JetBrains RubyMine
Exec="/opt/RubyMine/bin/rubymine.sh" %f
Icon=/opt/RubyMine/bin/RMlogo.svg
Comment=Develop with pleasure!
Categories=Development;IDE;
Terminal=false
StartupNotify=true
StartupWMClass=jetbrains-rubymine
```

**In-Place Upgrade**  

To do an in-place upgrade of a minor release simply uncompress the archive into the /opt/RubyMine directory and exclude the root folder in the archive.  
sudo tar -zxvf RubyMine-6.0.2.tar.gz --strip-components 1 -C /opt/RubyMine  
Icon-Tip-Square-Green.png If updating Major version it's best to start fresh.  

**RVM Support**  

You can create a .rvmrc RVM runtime configuration file in your project folders to load different Ruby versions and Gemsets.  
Examples:    
Load Ruby version 1.9.3 with Gemset named rubymine_default. If the gemset doesn't already exist, then create it.  
echo 'rvm use ruby-1.9.3@rubymine_default --create' > ~/Projects/.rvmrc  
Load Ruby version 1.8.7 with Gemset named rubymine_project01. If the gemset doesn't already exist, then create it.  
echo 'rvm use ruby-1.8.7@rubymine_project01 --create' > ~/Projects/Project01/.rvmrc  

**JVM Settings**  

JVM Settings are in set in this file /opt/RubyMine/bin/rubymine64.vmoptions  
The default memory may be low. If you have sufficient memory I recommend bumping up Xms, Xmx, XX:MaxPermSize  
```
-Xms128m
-Xmx512m
-XX:MaxPermSize=256m
-ea
-Dsun.io.useCanonCaches=false
-Djava.net.preferIPv4Stack=true
-XX:+UseCodeCacheFlushing
-XX:+UseConcMarkSweepGC
-XX:SoftRefLRUPolicyMSPerMB=50
-Dawt.useSystemAAFontSettings=lcd
```

**Increase inotify Max Setting**  

sudo vim /etc/sysctl.conf  
fs.inotify.max_user_watches = 524288  
sudo sysctl -p  