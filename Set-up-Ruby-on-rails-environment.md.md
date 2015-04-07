Set Up Guide :   
(1). install ruby via rvm  
```
sudo apt-get update  
sudo apt-get install curl  
\curl -sSL https://get.rvm.io | bash -s stable  
source /home/[username]/.rvm/scripts/rvm  
rvm install 1.9.3  
rvm use 1.9.3 --default  
```
Installing rails on ubuntu:  
sudo apt-get install rails  --单独安装，rubymine不可以使用此rails

sudo gem install rails      --安装到当前ruby的gem中，rubymine可以使用此rails  
可能遇到的错误:  
ZLib Missing?   -- sudo apt-get install zlib1g-dev  


maybe some errors occurred when use rails :  
Could not find gem 'jquery-rails (&gt;= 0) ruby':  
```
创建项目时遇到这个问题：Could not find gem 'jquery-rails (&gt;= 0) ruby' in any of the gem sources listed in your Gemfile，查了下，原因是还是因为ruby官网被墙了，只要按照http://ruby.taobao.org/所描述，修改


如果你是用 Bundle (Rails 项目)
修改你的 Gemfile 将 http://rubygems.org 改为 http://ruby.taobao.org/

source 'http://ruby.taobao.org/'

gem 'rails', '3.1.1'
 
然后进入项目目录，运行命令：$bundle install即可
```
> http://vslimit.iteye.com/blog/1490000  

Could not find a JavaScript runtime.  
```
使用rails new demo命令创建了一个名字为demo的项目，然后在demo/script目录下执行rails server命令，结果打印出了一堆错误信息。错误信息如下：

/home/xudong/.rvm/gems/ruby-1.8.7-p358/gems/execjs-1.3.0/lib/execjs/runtimes.rb:50:in `autodetect': Could not find a JavaScript runtime. See https://github.com/sstephenson/execjs for a list of available runtimes. (ExecJS::RuntimeUnavailable)
```
solution:  
```
execjs 还需要后端才能处理，想简单解决可以加上这个 Gem

gem 'therubyracer'
```
> https://ruby-china.org/topics/1605  

Installing Ruby on rails IDE: Rubymine:  
> http://makandracards.com/makandra/879-install-rubymine-under-ubuntu  
> http://blog.csdn.net/mutouyihao/article/details/6906646  破解码
  
(2). install DB postgresql  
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

(3). git clone & set up repo    
```
sudo apt-get install git  
set up git : https://help.github.com/articles/set-up-git/  
generate ssh key, add the key into git.eng.vmware.com  
git clone ssh://git@git.eng.vmware.com/pcf_scotzilla.git  
cd pcf_scotzilla/Pcf_Tracker  
```

**may occur when bundle :   
```
<1>. mysql relative occurred:  
   sudo apt-get install mysql-dev  

<2>. nokogiri relative occurred:  
   sudo apt-get install libxml2-dev  
   sudo apt-get install libxslt-dev  

<3>. postgresql relative occurred:   
   sudo apt-get install libpq-f*   

<4>. sqlite3 relative occurred:   
   sudo apt-get install libsqlite3-dev   --安装sqlite3开发库 

Installing gems:  
     bundle install   

Creating database model:  
rake db:create:all    
```

(4). install nginx  
```
gem install passenger  
sudo apt-get install libcurl4-openssl-dev  
rvmsudo passenger-install-nginx-module  
sudo vim /opt/nginx/conf/nginx.conf  

```
```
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
``` 
sudo /opt/nginx/sbin/nginx  


(5). export & import DB  
pg_dump -h localhost -U username dbname > db.sql  
psql -h localhost -U username -d dbname < db.sql  

