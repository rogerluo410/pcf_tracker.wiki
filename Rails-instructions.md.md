Rails guide           : http://guides.rubyonrails.org/getting_started.html   http://guides.ruby-china.org/
Rails building blocks : http://blog.csdn.net/column/details/ruby-on-rails-core.html  
Active Record         : http://guides.rubyonrails.org/active_record_querying.html  
Ruby guide            : http://www.kuqin.com/rubycndocument/index.html   http://apidock.com/ruby/ (API)   
Rails API             : http://api.rubyonrails.org/  

1.  Creating a controller with a action:
------------------------------------------  
`rails generate controller welcome index`   
`rails g controller articles`  

 资源可以被创建、读取、更新和删除，这些操作简称 CRUD。  
 Rails 提供了一个 resources 方法，可以声明一个符合 REST 架构的资源。创建文章资源后，config/routes.rb 文件   
 ```
  Rails.application.routes.draw do
 
  resources :articles
 
  root 'welcome#index'
end
 ```
 ```
  $ bin/rake routes
      Prefix Verb   URI Pattern                  Controller#Action
    articles GET    /articles(.:format)          articles#index
             POST   /articles(.:format)          articles#create
 new_article GET    /articles/new(.:format)      articles#new
edit_article GET    /articles/:id/edit(.:format) articles#edit
     article GET    /articles/:id(.:format)      articles#show
             PATCH  /articles/:id(.:format)      articles#update
             PUT    /articles/:id(.:format)      articles#update
             DELETE /articles/:id(.:format)      articles#destroy
        root GET    /                            welcome#index

 ```

**Unknown Action**  
Dont define a certain `Action` in a Controller.  

**Template is missing**  
产生这个错误的原因是，Rails 希望这样的常规动作有对应的视图，用来显示内容。没有视图可用，Rails 就报错了。  
```
Missing template articles/new, application/new with {locale:[:en], formats:[:html], handlers:[:erb, :builder, :coffee]}. Searched in: * "/path/to/blog/app/views"  

第一部分说明找不到哪个模板，这里，丢失的是 articles/new 模板。Rails 首先会寻找这个模板，如果找不到，再找名为 application/new 的模板。之所以这么找，是因为 ArticlesController 继承自 ApplicationController。  

后面一部分是个 Hash。:locale 表示要找哪国语言模板，默认是英语（"en"）。:format 表示响应使用的模板格式，默认为 :html，所以 Rails 要寻找一个 HTML 模板。:handlers 表示用来处理模板的程序，HTML 模板一般使用 :erb，XML 模板使用 :builder，:coffee 用来把 CoffeeScript 转换成 JavaScript。  

最后一部分说明 Rails 在哪里寻找模板。在这个简单的程序里，模板都存放在一个地方，复杂的程序可能存放在多个位置  

```

2. Creating Model  
----------------------------------------------
`rails generate model Article title:string text:text`  

rails generate model 命令会在 db/migrate 文件夹中生成一个数据库迁移文件。迁移是一个 Ruby 类，能简化创建和修改数据库结构的操作。Rails 使用 rake 任务运行迁移，修改数据库结构后还能撤销操作。迁移的文件名中有个时间戳，这样能保证迁移按照创建的时间顺序运行。  

db/migrate/20140120191729_create_articles.rb（还记得吗，你的迁移文件名可能有点不一样）文件的内容如下所示：  
```
class CreateArticles < ActiveRecord::Migration
  def change
    create_table :articles do |t|
      t.string :title
      t.text :text
 
      t.timestamps
    end
  end
end
```
运行迁移后，会创建 articles 表，以及一个字符串字段和文本字段。同时还会创建两个时间戳字段，用来跟踪记录的创建时间和更新时间。  
使用 rake 命令运行迁移：  `rake db:migrate`  




`rake db:migrate` , import tables into database created by us  

`rake db:seed`  

View routes   
`rake routes`
