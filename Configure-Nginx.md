让Nginx支持Ruby on rails框架  : http://blog.csdn.net/windowsxpwyd/article/details/8269614  
                               http://blog.csdn.net/jimyjimang/article/details/7195403  

深入理解nginx反向代理          : http://yangrong.blog.51cto.com/6945369/1297507


start nginx server : sudo /opt/nginx/sbin/nginx   
           default : /etc/init.d/nginx start  or service nginx start   

nginx.conf : Inside of /opt/nginx/conf   [default : /etc/nginx/...]  
`server { `  
  `listen 80;  `  
  `passenger_enabled on;  `  
  `root /home/roger/pcf_tracker/public  `  
  `rails_env production;  `  
  `...  `  
 `}  `  
1234545