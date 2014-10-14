Posgresql document : http://www.php100.com/manual/PostgreSQL8/  

**1.create database**  
`<1>sudo su to root `  
`<2>su postgres `  
`<3>psql connects to postgresql `  
`<4>create database pcf_development; create database pcf_production;`  
`<5>Take a look with '\l',check whether creating is successful or not`  

**2.modify pg_hba.conf which can let us login db without passwd**  
`<1>cd /etc/postgresql/9.3/main`  
`<2>edit pg.hba.conf,modify 'peer'/'md5' to 'trust'`  
Example:  
`# Database administrative login by Unix domain socket`  
`local   all             postgres                                trust`  
`# TYPE  DATABASE        USER            ADDRESS                 METHOD`  
`# "local" is for Unix domain socket connections only`  
`local   all             all                                     peer`  
`# IPv4 local connections:`  
`host    all             all             127.0.0.1/32            trust`  
`# IPv6 local connections:`  
`host    all             all             ::1/128                 md5`  

After editing,restart postgres service under root user or postgres user : /etc/init.d/postgres restart  

**3. rake db:migrate , import tables into database created by us**  

**4.Import data backup**  
before import or export , use `sudo su postgres`  
备份数据命令:pg_dump -h localhost -U 用户名 数据库名 > 备份文件名  
还原数据命令: psql -h localhost -U 用户名 -d 数据库名 < 备份的文件名  