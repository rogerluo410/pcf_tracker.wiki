Instruction : https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-nginx-for-ubuntu-12-04  

After generate files of .key & .crt , just modify nginx.conf file so that we can use https :  
`server {  `  
`listen  443 default_server ssl;`  
`ssl on;`  
`ssl_certificate   /etc/nginx/ssl/server.crt;`  
`ssl_certificate_key /etc/nginx/ssl/server.key;`  

`location =/ {`  
`root  /home/devops/staging/current/;`  
`index   index.html;`  
`}`  
`location ~ .*\.(gif|jpg|jpeg|png|bmp|swf|js|html|htm|css)$ {`  
`root  /home/devops/staging/current/;`  
`}`  
`server_name  webservers;`  
`location / {`  
`proxy_pass  http://webservers/;`  
`}`
`location /auth/v1.0 {`  
`proxy_pass  http://10.110.178.37;`  
`}`  
`location /v1 {`  
`proxy_pass  http://10.110.178.37;`  
`}`  
`}`  
`server {`  
`listen 80;`  
`server_name localhost; #local host ip`  
`rewrite ^ https://$server_name$request_uri? permanent;`  
`}`  