Set Up Guide :
1. install ruby via rvm  
```
sudo apt-get update  
sudo apt-get install curl  
\curl -sSL https://get.rvm.io | bash -s stable  
source /home/[username]/.rvm/scripts/rvm  
rvm install 1.9.3  
rvm use 1.9.3 --default  
```

2. install DB postgresql  
```
sudo apt-get install postgresql mysql-server mysql-dev*  
sudo vim /etc/postgresql/[postgres_version]/main/pg_hba.conf  
local all postgres peer ===> local all postgres trust  
host all all 127.0.0.1/32 md5 ===> host all all 127.0.0.1/32 trust  
restart postgres : sudo /etc/init.d/postgresql restart   
```
```
sudo su postgres  
psql  
#create databse pcf_development  
#create databse pcf_production  
psql -d pcf_production  
\d view tables  
\l   view dbs  
\q  quit   
```

3. git clone & set up repo    
```
sudo apt-get install git  
set up git : https://help.github.com/articles/set-up-git/  
generate ssh key, add the key into git.eng.vmware.com  
git clone ssh://git@git.eng.vmware.com/pcf_scotzilla.git  
cd pcf_scotzilla/Pcf_Tracker  
```

**may occur when bundle :   
```
1. mysql relative occurred:  
   sudo apt-get install mysql-dev  

2. nokogiri relative occurred:  
   sudo apt-get install libxml2-dev  
   sudo apt-get install libxslt-dev  

3. postgresql relative occurred:   
   sudo apt-get install libpq-f*   

Installing gems:  
     bundle install   

Creating database model:  
rake db:create:all    
```
4. install nginx  
```
gem install passenger  
sudo apt-get install libcurl4-openssl-dev  
rvmsudo passenger-install-nginx-module  
sudo vim /opt/nginx/conf/nginx.conf  

```
###############################  
server {
listen 80;
server_name localhost;
+ root /home/devops/Pcf_Tracker/public; # <--- be sure to point to 'public'!
+ passenger_enabled on;
+ rails_env production;  

# location / {
# root html;
# index index.html index.htm;
# }
###############################
``` 
sudo /opt/nginx/sbin/nginx  


5. export & import DB  
pg_dump -h localhost -U username dbname > db.sql  
psql -h localhost -U username -d dbname < db.sql  


