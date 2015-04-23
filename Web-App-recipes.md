1. 照片文件存放在哪里比较好，数据库 or 文件系统？  
```
  I'm in charge of some applications that manage many TB of images. We've found that storing file paths in the database to be best.

There are a couple of issues:

database storage is usually more expensive than file system storage
you can super-accelerate file system access with standard off the shelf products
for example, many web servers use the operating system's sendfile() system call to asynchronously send a file directly from the file system to the network interface. Images stored in a database don't benefit from this optimization.
things like web servers, etc, need no special coding or processing to access images in the file system
databases win out where transactional integrity between the image and metadata are important.
it is more complex to manage integrity between db metadata and file system data
it is difficult (within the context of a web application) to guarantee data has been flushed to disk on the filesystem
```
> http://stackoverflow.com/questions/3748/storing-images-in-db-yea-or-nay  

2.怎么防止sql注入式攻击 in Ruby？  
```
From: http://guides.rubyonrails.org/active_record_querying.html#pure-string-conditions

This code

....("orders_count = ?", params[:orders])
is highly preferable to this code:

....("orders_count = #{params[:orders]}")
because of argument safety. Putting the variable directly into the conditions string will pass the variable to the database as-is. This means that it will be an unescaped variable directly from a user who may have malicious intent. If you do this, you put your entire database at risk because once a user finds out he or she can exploit your database they can do just about anything to it. Never ever put your arguments directly inside the conditions string.  
```
> http://stackoverflow.com/questions/16644371/prevent-sql-injection-in-rails  

3.soap ， restful 这些概念？ 


4.Best practice: escape, or encodeURI / encodeURIComponent 
You have three options:

escape() will not encode: @*/+

encodeURI() will not encode: ~!@#$&*()=:/,;?+'

encodeURIComponent() will not encode: ~!*()'

But in your case, if you want to pass a URL into a GET parameter of other page, you should use escape or encodeURIComponent, but not encodeURI.

> http://stackoverflow.com/questions/75980/best-practice-escape-or-encodeuri-encodeuricomponent
> http://stackoverflow.com/questions/332872/encode-url-in-javascript
