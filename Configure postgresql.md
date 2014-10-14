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

**3.Import data backup**  
before import or export , use `sudo su postgres`  
备份数据命令:pg_dump -h localhost -U 用户名 数据库名 > 备份文件名  
还原数据命令: psql -h localhost -U 用户名 -d 数据库名 < 备份的文件名  

Backup Script :  
`#! /bin/bash  `

`database_name="$1"  `  
`backup_name="$2"  `  
`if [ -z "$database_name" ] && [ -z "$backup_name" ]; then  `  
       `echo "Usage: $(basename ) <database name> <backup name>"  `  
       `exit 11  `  
`fi  `  

`fail_if_error() {  `  
   `[  != 0 ]  && {  `  
    `unset PASSPHRASE  `  
    `exit 10  `  
   `}  `  
`}  `  

`#Generate a passphrase  `
`export PASSPHRASE=$(head -c 500 /dev/urandom | tr -dc a-z0-9A-Z | head -c 128; echo)  `

`pg_dump  $database_name > $backup_name  `
`fail_if_error $?  `
