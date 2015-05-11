Rails guide           : http://guides.rubyonrails.org/getting_started.html   http://guides.ruby-china.org/
Rails building blocks : http://blog.csdn.net/column/details/ruby-on-rails-core.html  
Active Record         : http://guides.rubyonrails.org/active_record_querying.html  
Ruby guide            : http://www.kuqin.com/rubycndocument/index.html   http://apidock.com/ruby/ (API) 
                        http://ruby-doc.com/docs/ProgrammingRuby/    
Rails API             : http://api.rubyonrails.org/  
top-10-mistakes-that-rails-programmers-make:  
http://www.toptal.com/ruby-on-rails/top-10-mistakes-that-rails-programmers-make  

1.  Creating a controller with a action:
------------------------------------------  
`rails generate controller welcome index`   
`rails g controller articles`  
**在 Ruby 中，方法分为 public、private 和 protected 三种，只有 public 方法才能作为控制器的动作 **   

 资源可以被创建、读取、更新和删除，这些操作简称 CRUD。  
 Rails 提供了一个 resources 方法，可以声明一个符合 REST 架构的资源。创建文章资源后，config/routes.rb 文件   
 ```
  Rails.application.routes.draw do
 
  resources :articles
 
  root 'welcome#index'
end
 ```
View routes:     
`rake routes`  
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
产生这个错误的原因是，Rails 希望这样的常规动作有对应的视图，用来显示内容。没有视图可用，Rails 就报错了(Every action has a corresponding view page[视图模板])。  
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
`rake db:migrate` , import tables into database created by us --数据迁移
`rake db:seed`      --数据迁移中的常量，可以在migrate之后执行


3. Saving data in Controller  
--------------------------------
```
def create
  @article = Article.new(params[:article])
 
  @article.save
  redirect_to @article
end
```
在 Rails 中，每个模型可以使用各自的属性初始化，自动映射到数据库字段上。create 动作中的第一行就是这个目的（还记得吗，params[:article] 就是我们要获取的属性）。@article.save 的作用是把模型保存到数据库中。保存完后转向 show 动作。稍后再编写 show 动作。  @article.save 返回一个布尔值，表示保存是否成功。  

4. Showing data on Page  
-------------------------
我们在 rake routes 的输出中看到，show 动作的路由是：  
```
article GET    /articles/:id(.:format)      articles#show
```
我们要在 app/controllers/articles_controller.rb 文件中添加 show 动作，以及相应的视图文件:  
```
def show
  @article = Article.find(params[:id])
end
```
有几点要注意。我们调用 Article.find 方法查找想查看的文章，传入的参数 params[:id] 会从请求中获取 :id 参数。我们还把文章对象存储在一个实例变量中（以 @ 开头的变量），只有这样，变量才能在视图中使用。  

然后，新建 app/views/articles/show.html.erb 文件，写入下面的代码：  
```
  <p>
  <strong>Title:</strong>
  <%= @article.title %>
</p>
 
<p>
  <strong>Text:</strong>
  <%= @article.text %>
</p>
```

5. Adding data validation  http://guides.ruby-china.org/active_record_validations.html  
--------------------------
Article 类继承自 ActiveRecord::Base。Active Record 提供了很多功能，包括：基本的数据库 CRUD 操作，数据验证，复杂的搜索功能，以及多个模型之间的关联。  
```
class Photo < ActiveRecord::Base
  attr_accessible :photo_name, :photo_addr, :photo_code, :photo_desc
end
```
Rails 为模型提供了很多方法，用来验证传入的数据。打开 app/models/photo.rb 文件，修改成:  
```
class Article < ActiveRecord::Base
  validates :title, presence: true,
                    length: { minimum: 5 }
end
```
添加的这段代码可以确保每篇文章都有一个标题，而且至少有五个字符。在模型中可以验证数据是否满足多种条件，包括：字段是否存在、是否唯一，数据类型，以及关联对象是否存在。  

`添加数据验证后，如果把不满足验证条件的文章传递给 @article.save，会返回 false。` 打开 app/controllers/articles_controller.rb 文件，会发现，我们还没在 create 动作中检查 @article.save 的返回结果。如果保存失败，应该再次显示表单。为了实现这种功能，请打开 app/controllers/articles_controller.rb 文件，把 new 和 create 动作改成：
```
def new
  @article = Article.new
end
 
def create
  @article = Article.new(article_params)
 
  if @article.save
    redirect_to @article  #What this means? 
  else
    render 'new' #渲染new 这个Action的视图
  end
end
 
private
  def article_params
    params.require(:article).permit(:title, :text)
  end 
```
在 new 动作中添加了一个实例变量 @article。稍后你会知道为什么要这么做。

注意，在 create 动作中，如果保存失败，调用的是 render 方法而不是 redirect_to 方法。用 render 方法才能在保存失败后把 @article 对象传给 new 动作的视图。渲染操作和表单提交在同一次请求中完成；而 redirect_to 会让浏览器发起一次新请求。  

**redirect_to @article  #What this means?**  
```
redirect_to documentation

redirect_to(options = {}, response_status = {}) Redirects the browser to the target specified in options. Record - The URL will be generated by calling url_for with the options, which will reference a named URL for that record.
So when one does redirect_to(@book) @book is a specific record with and id .

Thus the associated records (in this case @book) show method is used as a template.

In addition to above, if you look at the routes.rb file which defines these paths you will notice

resources :books
Now this route is essentially translated as (you can see by running rake routes)

    books GET    /books(.:format)                   books#index
          POST   /books(.:format)                   books#create
 new_book GET    /books/new(.:format)               books#new
edit_book GET    /books/:id/edit(.:format)          books#edit
     book GET    /books/:id(.:format)               books#show
          PUT    /books/:id(.:format)               books#update
          DELETE /books/:id(.:format)               books#destroy
Notice the book GET /books/:id books#show - which gets matched when you do redirect_to(@book)
```

6. Adding the second model
--------------------------------
`rails generate model Comment commenter:string body:text article:references`  

除了模型文件，Rails 还生成了一个迁移文件，用来创建对应的数据表：  
```
class CreateComments < ActiveRecord::Migration
  def change
    create_table :comments do |t|
      t.string :commenter
      t.text :body
 
      # this line adds an integer column called `article_id`.
      t.references :article, index: true
 
      t.timestamps
    end
  end
end
```
t.references 这行代码为两个模型的关联创建一个外键字段，同时还为这个字段创建了索引。下面运行这个迁移： `rake db:migrate` 

6.2 模型关联  http://guides.ruby-china.org/association_basics.html
------------------------
使用 Active Record 关联可以轻易的建立两个模型之间的关系。  
```
  class Comment < ActiveRecord::Base
     belongs_to :article
  end
```  
我们要编辑 app/models/article.rb 文件，加入这层关系的另一端：  
```
   class Article < ActiveRecord::Base
         has_many :comments
         validates :title, presence: true,
                           length: { minimum: 5 }
   end
```
和 article 控制器一样，添加路由后 Rails 才知道在哪个地址上查看评论。打开 config/routes.rb 文件，按照下面的方式修改：
http://guides.ruby-china.org/routing.html  --路由全解  
```
  resources :articles do
     resources :comments
  end
```

6.3删除关联对象
------------------------
如果删除一篇文章，也要删除文章中的评论，不然这些评论会占用数据库空间。在 Rails 中可以在关联中指定 dependent 选项达到这一目的。把 Article 模型（app/models/article.rb）修改成：  
```
   class Article < ActiveRecord::Base
         has_many :comments, dependent: :destroy
         validates :title, presence: true,
                           length: { minimum: 5 }
   end
```

7 安全
------------------------
Rails 提供了一种简单的 HTTP 身份认证机制可以避免出现这种情况。  

在 ArticlesController 中，我们要用一种方法禁止未通过认证的用户访问其中几个动作。我们需要的是 http_basic_authenticate_with 方法，通过这个方法的认证后才能访问所请求的动作。  

要使用这个身份认证机制，需要在 ArticlesController 控制器的顶部调用 http_basic_authenticate_with 方法。除了 index 和 show 动作，访问其他动作都要通过认证，所以在 app/controllers/articles_controller.rb 中，要这么做：  
```
class ArticlesController < ApplicationController
 
  http_basic_authenticate_with name: "dhh", password: "secret", except: [:index, :show]
 
  def index
    @articles = Article.all
  end
```
其他的身份认证方法也可以在 Rails 程序中使用。其中两个比较流行的是 Devise 引擎和 Authlogic gem .    

8. Active record querying interface http://guides.rubyonrails.org/active_record_querying.html
------------------------------------------
active record 提供的查询方法包括 scope定义的方法 ， 都是类方法！！ `Photo.first 、 Photo.all ...`

The methods are:  
```
all
bind  
create_with
distinct
eager_load
extending
from
group
having
includes
joins
limit
lock
none
offset
order
preload
readonly
references
reorder
reverse_order
select
uniq
where
```

**(1) find**  
```
# Find the client with primary key (id) 10.  
client = Client.find(10)  
# => #<Client id: 10, first_name: "Ryan">  
```
```
# Find the clients with primary keys 1 and 10.  
client = Client.find([1, 10]) # Or even Client.find(1, 10)  
# => [#<Client id: 1, first_name: "Lifo">, #<Client id: 10, first_name: "Ryan">]  
```
The SQL equivalent of the above is:  
SELECT * FROM clients WHERE (clients.id IN (1,10))  

**(2) take**    
The take method retrieves a record without any implicit ordering.   
client = Client.take  
```
# => #<Client id: 1, first_name: "Lifo">    
```
The SQL equivalent of the above is:  
SELECT * FROM clients LIMIT 1  

client = Client.take(2)  ==> SELECT * FROM clients LIMIT 2

**The take method returns nil if no record is found and no exception will be raised.**   

**(3) first**   
The first method finds the first record ordered by the primary key.   
client = Client.first => #<Client id: 1, first_name: "Lifo">  
The SQL equivalent of the above is:  
SELECT * FROM clients ORDER BY clients.id ASC LIMIT 1  

client = Client.first(3) ==> SELECT * FROM clients ORDER BY clients.id ASC LIMIT 3  

**The first method returns nil if no matching record is found and no exception will be raised.**  

**(4) last , which is the same functionality as `first`**  
client = Client.last(3) ==> SELECT * FROM clients ORDER BY clients.id DESC LIMIT 3  

**(5) find_by**  
The find_by method finds `the first record` matching some conditions.  

```
Client.find_by first_name: 'Lifo'
# => #<Client id: 1, first_name: "Lifo">
 
Client.find_by first_name: 'Jon'
# => nil
```
It is equivalent to writing:  
```
Client.where(first_name: 'Lifo').take  
```

The `find_by!` method behaves exactly like find_by, except that it will raise ActiveRecord::RecordNotFound if no matching record is found. For example:  
```
Client.find_by! first_name: 'does not exist'
# => ActiveRecord::RecordNotFound
``` 

**(6) Conditions: where**  
```
Client.where("orders_count = ? AND locked = ?", params[:orders], false)  
```

**hash conditions:**    
Client.where(locked: true)  
Client.where('locked' => true)  

```
Article.where(author: author) #hash
Author.joins(:articles #symbol).where(articles: { author: author } #hash)
```

**range conditions:**  
```
Client.where(created_at: (Time.now.midnight - 1.day)..Time.now.midnight)  0..5 ==> [0,5] or 0...5 ==> [0,5) 
SELECT * FROM clients WHERE (clients.created_at BETWEEN '2008-12-21 00:00:00' AND '2008-12-22 00:00:00')
```  

**subset conditions:**  
Client.where(orders_count: [1,3,5]) ==> SELECT * FROM clients WHERE (clients.orders_count IN (1,3,5))  

**not conditions:**  
Article.where.not(author: author)  

**(7) Ordering**  
```
Client.order(:created_at)
# OR
Client.order("created_at")

Client.order(created_at: :desc)
# OR
Client.order(created_at: :asc)
# OR
Client.order("created_at DESC")
# OR
Client.order("created_at ASC")

Client.order("orders_count ASC").order("created_at DESC")
# SELECT * FROM clients ORDER BY orders_count ASC, created_at DESC
```

**(8) Selecting Specific Fields**  
Client.select("viewable_by, locked")  ==> SELECT viewable_by, locked FROM clients  

Be careful because this also means you're initializing a model object `with only the fields that you've selected`. If you attempt to access a field that is not in the initialized record you'll receive:  

**ActiveModel::MissingAttributeError: missing attribute: <attribute>**  

Client.select(:name).distinct ==> SELECT DISTINCT name FROM clients

**(9) Optimistic Locking(乐观锁) and Pessimistic Locking(悲观锁)**  

**(10) Joining tables**  

 **Using a String SQL Fragment：**  
  Client.joins('LEFT OUTER JOIN addresses ON addresses.client_id = clients.id')  
  ==> SELECT clients.* FROM clients LEFT OUTER JOIN addresses ON addresses.client_id = clients.id  

  **Using Array/Hash of Named Associations:**  
   This method only works with INNER JOIN!  
   ```
class Category < ActiveRecord::Base
  has_many :articles
end
 
class Article < ActiveRecord::Base
  belongs_to :category
  has_many :comments
  has_many :tags
end
 
class Comment < ActiveRecord::Base
  belongs_to :article
  has_one :guest
end
 
class Guest < ActiveRecord::Base
  belongs_to :comment
end
 
class Tag < ActiveRecord::Base
  belongs_to :article
end
   ```
   **Joining a Single Association :**  
  Category.joins(:articles) ==> SELECT categories.* FROM categories INNER JOIN articles ON articles.category_id = categories.id  

  **Joining Multiple Associations :**  
  Article.joins(:category, :comments) ==> SELECT articles.* FROM articles  
  INNER JOIN categories ON `articles.category_id = categories.id`  
  INNER JOIN comments ON `comments.article_id = articles.id`  
  
  **Joining Nested Associations (Single Level):**  
  Article.joins(comments: :guest)  ==> SELECT articles.* FROM articles  
  INNER JOIN comments ON `comments.article_id = articles.id`  
  INNER JOIN guests ON `guests.comment_id = comments.id`    

  **Joining Nested Associations (Multiple Level)：**  
  Category.joins(articles: [{ comments: :guest }, :tags])  ==>  
  ```
   SELECT categories.* FROM categories
  INNER JOIN articles ON articles.category_id = categories.id
  INNER JOIN comments ON comments.article_id = articles.id
  INNER JOIN guests ON guests.comment_id = comments.id
  INNER JOIN tags ON tags.article_id = articles.id
  ```

  **Specifying Conditions on the Joined Tables:**  
  ```
  time_range = (Time.now.midnight - 1.day)..Time.now.midnight  
Client.joins(:orders).where('orders.created_at' => time_range)  
  ```
  An alternative and cleaner syntax is to nest the hash conditions:  
  ```
  time_range = (Time.now.midnight - 1.day)..Time.now.midnight
Client.joins(:orders).where(orders: { created_at: time_range })
  ```

  **(11)Scope**  
  Source code:  
  ```
   # File activerecord/lib/active_record/scoping/named.rb, line 141
def scope(name, body, &block)
  unless body.respond_to?(:call)
    raise ArgumentError, 'The scope body needs to be callable.'
  end

  if dangerous_class_method?(name)
    raise ArgumentError, "You tried to define a scope named \"#{name}\" on the model \"#{self.name}\", but Active Record already defined a class method with the same name."
  end

  extension = Module.new(&block) if block

  singleton_class.send(:define_method, name) do |*args|
    scope = all.scoping { body.call(*args) }
    scope = scope.extending(extension) if extension

    scope || all
  end
end
  ```

Applying:  
```
class Article < ActiveRecord::Base
  scope :published, -> { where(published: true) }
end
```

This is exactly the same as defining a class method, and which you use is a matter of personal preference:  

```
class Article < ActiveRecord::Base
  def self.published
    where(published: true)
  end
end
``` 
 
To call this published scope we can call it on either the class:  
```
  Article.published # => [published articles]  

  category = Category.first
  category.articles.published # => [published articles belonging to this category]
```

**Passing in arguments:**  
```
  class Article < ActiveRecord::Base
        scope :created_before, ->(time) { where("created_at < ?", time) }
  end
```

  **(12) find_or_create_by and find_or_create_by!**  
The find_or_create_by method checks whether a record with the attributes exists. If it doesn't, then create is called.  

You can also use find_or_create_by! to `raise an exception` if the new record is invalid.   
```
validates :orders_count, presence: true  
Client.find_or_create_by!(first_name: 'Andy')  
 # => ActiveRecord::RecordInvalid: Validation failed: Orders count can't be blank
```

  **(13)pluck**  
pluck can be used to query single or multiple columns from the `underlying` table of a model.  
Client.where(active: true).pluck(:id)  
  **SELECT id FROM clients WHERE active = 1**  
  => [1, 2, 3]  
 
Client.distinct.pluck(:role)   
 **SELECT DISTINCT role FROM clients**  
 => ['admin', 'member', 'guest']  
 
Client.pluck(:id, :name)  
  **SELECT clients.id, clients.name FROM clients**    
  => [ [1, 'David'], [2, 'Jeremy'], [3, 'Jose'] ]  

**pluck makes it possible to replace code like:**  
```
Client.select(:id).map { |c| c.id }
 or
Client.select(:id).map(&:id)
 or
Client.select(:id, :name).map { |c| [c.id, c.name] }
```
with:
```
Client.pluck(:id)
 or
Client.pluck(:id, :name)
```

**Unlike select, pluck directly converts a database result into a `Ruby Array`, without constructing `ActiveRecord objects`. This can mean better performance for a large or often-running query. However, any model method overrides will not be available. For example:**  

```
class Client < ActiveRecord::Base  
  def name
    "I am #{super}"
  end
end
```
 
Client.select(:name).map &:name  
 => [ "I am David", "I am Jeremy", "I am Jose" ]
 
Client.pluck(:name)  
 => [ "David", "Jeremy", "Jose" ]  

**Furthermore, unlike select and other Relation scopes, pluck triggers an immediate query, and thus cannot be chained with any further scopes, although it can work with scopes already constructed earlier:**  

Client.pluck(:name).limit(1)  
 => NoMethodError: undefined method `limit' for #<Array:0x007ff34d3ad6d8>  
 
Client.limit(1).pluck(:name)  
 => ["David"]  

  **(14)eager_load**  
 Forces eager loading by performing a `LEFT OUTER JOIN` on args:  
```
 User.eager_load(:posts)
  => SELECT "users"."id" AS t0_r0, "users"."name" AS t0_r1, ...
FROM "users" LEFT OUTER JOIN "posts" ON "posts"."user_id" =
"users"."id"
```

  **(15)from**  
 Specifies table from which the records will be fetched. For example:
```
Topic.select('title').from('posts')
# => SELECT title FROM posts
Can accept other relation objects. For example:

Topic.select('title').from(Topic.approved)
# => SELECT title FROM (SELECT * FROM topics WHERE approved = 't') subquery

Topic.select('a.title').from(Topic.approved, :a)
# => SELECT a.title FROM (SELECT * FROM topics WHERE approved = 't') a
```

   **(16)preload(*args)**  
Allows preloading of args, in the same way that includes does:  
```
User.preload(:posts)
=> SELECT "posts".* FROM "posts" WHERE "posts"."user_id" IN (1, 2, 3)
```

  **(17)readonly(value = true)**   
Sets readonly attributes for the returned relation. If value is true (default), attempting to update a record will result in an error.    
```
users = User.readonly
users.first.save
=> ActiveRecord::ReadOnlyRecord: ActiveRecord::ReadOnlyRecord
``` 

9. Active Record 数据库迁移http://guides.ruby-china.org/active_record_migrations.html    
-----------------------------------------
迁移是 Active Record 提供的一个功能，按照时间顺序管理数据库模式。使用迁移，无需编写 SQL，使用简单的 Ruby DSL 就能修改数据表。  

数据库中一开始什么也没有，各个迁移会添加或删除数据表、字段或记录。Active Record 知道如何按照时间线更新数据库，不管数据库现在的模式如何，都能更新到最新结构。同时，Active Record 还会更新 `db/schema.rb` 文件，**匹配最新的数据库结构**。   


  **(1) 创建迁移**  
  迁移文件存储在 db/migrate 文件夹中，每个迁移保存在一个文件中。文件名采用 YYYYMMDDHHMMSS_create_products.rb 形式，即一个 UTC 时间戳后加以下划线分隔的迁移名。迁移的类名（驼峰式）要和文件名时间戳后面的部分匹配。例如，在 20080906120000_create_products.rb 文件中要定义 `CreateProducts` 类；在 20080906120001_add_details_to_products.rb 文件中要定义 `AddDetailsToProducts` 类。文件名中的时间戳决定要运行哪个迁移，以及按照什么顺序运行。**从其他程序中复制迁移，或者自己生成迁移时，要注意运行的顺序。**

  Active Record 提供了一个生成器：  
   rails generate migration AddPartNumberToProducts  --驼峰式命名
   这个命令生成一个空的迁移
  ```
     class AddPartNumberToProducts < ActiveRecord::Migration
          def change
          end
     end
  ```

  如果迁移的名字是“AddXXXToYYY”或者“RemoveXXXFromYYY”这种格式，而且后面跟着一个字段名和类型列表，那么迁移中会生成合适的 add_column 或 remove_column 语句。    
 ```
    rails generate migration AddPartNumberToProducts part_number:string
 ```
 Generate it: 
 ```
   class AddPartNumberToProducts < ActiveRecord::Migration
        def change
          add_column :products, :part_number, :string
        end
   end
 ```
 如果想为新建的字段创建添加索引，可以这么做：  
```
rails generate migration AddPartNumberToProducts part_number:string:index  --组合索引是怎么写？
```
这个命令生成的迁移如下：   
```
  class AddPartNumberToProducts < ActiveRecord::Migration
    def change
       add_column :products, :part_number, :string
       add_index :products, :part_number
    end
  end
```
 **使用 up 和 down 方法**  
 在迁移中可以不用 change 方法，而用 up 和 down 方法。up 方法定义要对数据库模式做哪些操作，down 方法用来撤销这些操作。  
```
class ExampleMigration < ActiveRecord::Migration
  def up
    create_table :products do |t|
      t.references :category
    end
 
    # add a foreign key
    execute <<-SQL
      ALTER TABLE products
        ADD CONSTRAINT fk_products_categories
        FOREIGN KEY (category_id)
        REFERENCES categories(id)
    SQL
 
    add_column :users, :home_page_url, :string
    rename_column :users, :email, :email_address
  end
 
  def down
    rename_column :users, :email_address, :email
    remove_column :users, :home_page_url
 
    execute <<-SQL
      ALTER TABLE products
        DROP FOREIGN KEY fk_products_categories
    SQL
 
    drop_table :products
  end
end
```

 **运行迁移：**  rake db:migrate VERSION=20080906120000  
 如果 20080906120000 比当前的版本高，上面的命令就会执行所有 20080906120000 之前（包括 20080906120000）的迁移中的 change 或 up 方法，但不会运行 20080906120000 之后的迁移。如果回滚迁移，则会执行 20080906120000 之前（不包括 20080906120000）的迁移中的 down 方法。  
 
 **回滚：**  rake db:rollback  
这个命令会回滚上一次迁移，撤销 change 方法中的操作，或者执行 down 方法。如果想撤销多个迁移，可以使用 STEP 参数：  
 `rake db:rollback STEP=3`  

 **搭建数据库**  rake db:setup 任务会创建数据库，加载模式，并填充种子数据。  

 **重建数据库**  rake db:reset 任务会删除数据库，然后重建，等价于 `rake db:drop` `rake db:setup`。  

 **运行指定的迁移**  rake db:migrate:up VERSION=20080906120000  
这个命令会执行 20080906120000 迁移中的 change 方法或 up 方法。db:migrate:up 首先会检测指定的迁移是否已经运行，如果 Active Record 任务已经执行，就不会做任何操作。  

 **在不同的环境中运行迁移**  
 默认情况下，rake db:migrate 任务在 development 环境中执行.  
 rake db:migrate RAILS_ENV=test  
   

10. Active Record 关联 http://guides.ruby-china.org/association_basics.html
-------------------------------------------------------------

定义的关联方法都是对象去调用！！！

 Why should we use association in rails? It defines the relationships between two models, and the association methods will take a cache which stores the latest querying result for improving efficiency.    
```
customer.orders                 # retrieves orders from the database
customer.orders.size            # uses the cached copy of orders
customer.orders.empty?          # uses the cached copy of orders
```
What if the other part of the programming updates the data, how should we reload the cache, It's so easy, only if passing `true` parameter while calling the association methods.    
```
customer.orders                 # retrieves orders from the database
customer.orders.size            # uses the cached copy of orders
customer.orders(true).empty?    # discards the cached copy of orders
                                # and goes back to the database
```

The main and all association methods are :  
```
has_one
has_many
belongs_to
has_one :through
has_many :through
has_and_belongs_to_many
```

**(1) The first introduce is about `has_one`:**  
`has_one` will establish a one-to-one association between two models, this association represents a model instance has or includes the other model instance.  
```
class Supplier < ActiveRecord::Base
  has_one :account
end
```
Relevant migration as follows:  
```
class CreateSuppliers < ActiveRecord::Migration
  def change
    create_table :suppliers do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :accounts do |t|
      t.belongs_to :supplier   #pay attention to the method : belongs_to 
      t.string :account_number
      t.timestamps
    end
  end
end
```    

**(2) has_many association**  
`has_many` association establishes a one-to-many relationships between the two models.  Usually, it's used on the other side of the association in terms of one side uses `belongs_to`.    
```
class Customer < ActiveRecord::Base
  has_many :orders  #order needs to be declared as orders.  
end
```
![](http://guides.ruby-china.org/images/has_many.png)

relevant migration as follows:  
```
class CreateCustomers < ActiveRecord::Migration
  def change
    create_table :customers do |t|
      t.string :name
      t.timestamps
    end
 
    create_table :orders do |t|
      t.belongs_to :customer
      t.datetime :order_date
      t.timestamps
    end
  end
end
```  

**(3) belongs_to association**  
`belongs_to` will establish a one-to-one association also, it declares that one model belongs to the other one.  
Note also that the name behind method `belongs_to` needs singular form. 
```
class Order < ActiveRecord::Base
  belongs_to :customer
end
```
![](http://guides.ruby-china.org/images/belongs_to.png)  


**(4) has_many :through**  
`has_many :through` establishes a many-to-many association. 这种关联表示一个模型的`实例`可以`借由第三个模型`，拥有零个和多个另一个模型的实例。   
例如，在看病过程中，病人要和医生预约时间。这中间的关联声明如下：  
```
class Physician < ActiveRecord::Base
  has_many :appointments
  has_many :patients, through: :appointments #=> or :through => :appointments 
end
 
class Appointment < ActiveRecord::Base
  belongs_to :physician
  belongs_to :patient
end
 
class Patient < ActiveRecord::Base
  has_many :appointments
  has_many :physicians, through: :appointments  #=> or :through => :appointments 
end
```
**Physician** gets `through` **appointments**, and then has many **patients**  
**Patient**   gets `through` **appointments**, and then has many **physicians**  

![](http://guides.ruby-china.org/images/has_many_through.png)  

连接模型中的集合可以使用 API 关联。例如：  
physician.patients = patients  

**(5) has_one :through**  
It's similar with `has_many :through`, the only different part is it is a one-to-one association.  
```
class Supplier < ActiveRecord::Base
  has_one :account
  has_one :account_history, through: :account
end
 
class Account < ActiveRecord::Base
  belongs_to :supplier
  has_one :account_history
end
 
class AccountHistory < ActiveRecord::Base
  belongs_to :account
end
```

![](http://guides.ruby-china.org/images/has_one_through.png)  

**(6) has_and belongs_to_many**  
has_and_belongs_to_many 关联之间建立两个模型之间的多对多关系，不借由第三个模型。  
```
class Assembly < ActiveRecord::Base
  has_and_belongs_to_many :parts
end
 
class Part < ActiveRecord::Base
  has_and_belongs_to_many :assemblies
end
```

**(7) 多态关联**  
关联还有一种高级用法，“多态关联”。在多态关联中，在同一个关联中，模型(该模型还有继承关系)可以属于其他多个模型。  
```
class Picture < ActiveRecord::Base
  belongs_to :imageable, polymorphic: true
end
 
class Employee < ActiveRecord::Base
  has_many :pictures, as: :imageable
end
 
class Product < ActiveRecord::Base
  has_many :pictures, as: :imageable
end
```

**(8) 双向关联**  
一般情况下，都要求能在关联的两端进行操作。例如，有下面的关联声明：  
```
class Customer < ActiveRecord::Base
  has_many :orders
end
 
class Order < ActiveRecord::Base
  belongs_to :customer
end
```

默认情况下，Active Record 并不知道这个关联中两个模型之间的联系。可能导致同一对象的两个副本不同步：  
```
 c = Customer.first
o = c.orders.first
c.first_name == o.customer.first_name # => true    o.customer ==> belongs_to :customer
c.first_name = 'Manny'
c.first_name == o.customer.first_name # => false

```
之所以会发生这种情况，是因为 c 和 o.customer 在内存中是同一数据的两钟表示，修改其中一个并不会刷新另一个。Active Record 提供了 :inverse_of 选项，可以告知 Rails 两者之间的关系：  
```
class Customer < ActiveRecord::Base
  has_many :orders, inverse_of: :customer
end
 
class Order < ActiveRecord::Base
  belongs_to :customer, inverse_of: :orders
end
```
这么修改之后，Active Record 就只会加载一个顾客对象，避免数据的不一致性，提高程序的执行效率：  
```
c = Customer.first
o = c.orders.first
c.first_name == o.customer.first_name # => true
c.first_name = 'Manny'
c.first_name == o.customer.first_name # => true
```

inverse_of 有些限制：  
**不能和一个牵扯第三模型的选项同时使用**    
不能和 :through 选项同时使用；  
不能和 :polymorphic 选项同时使用；  
不能和 :as 选项同时使用；  
在 belongs_to 关联中，会忽略 has_many 关联的 inverse_of 选项；   

**不管怎样，Rails 都不会自动创建外键字段，你要自己在迁移中创建。**  


**belongs_to 关联支持以下选项：**  
:autosave 如果把 :autosave 选项设为 true，保存父对象时，会自动保存所有子对象，并把标记为析构的子对象销毁。    
:class_name  如果另一个模型无法从关联的名字获取，可以使用 :class_name 选项指定模型名。  
:counter_cache  可以提高统计所属对象数量操作的效率。  `belongs_to :customer, counter_cache: true`                                       
                                                  @customer.orders.size 这样声明关联后，Rails 会及时更新缓存，调用                                         
                                                  size 方法时返回缓存中的值。  
```
这样声明关联后，如果想知道 @customer.orders.size 的结果，就要在数据库中执行 COUNT(*) 查询。如果不想执行这个查询，可以在声明 belongs_to 关联的模型中加入计数缓存功能：
class Order < ActiveRecord::Base
  belongs_to :customer, counter_cache: true
end
class Customer < ActiveRecord::Base
  has_many :orders
end
```                                                                      
:dependent  :dependent 选项的值有两个：
            :destroy：销毁对象时，也会在关联对象上调用 destroy 方法；  
            :delete：销毁对象时，关联的对象不会调用 destroy 方法，而是直接从数据库中删除； 
:foreign_key   用来存储外键的字段名是关联名后加 _id  不管怎样，Rails 都不会自动创建外键字段，你要自己在迁移中创建。  
:inverse_of    :inverse_of 选项指定 belongs_to 关联另一端的 has_many 和 has_one 关联名。  
:polymorphic  选项为 true 时表明这是个多态关联  
:touch    如果把 :touch 选项设为 true，保存或销毁对象时，关联对象的 updated_at 或 updated_on 字段会自动设为当前时间戳。
:validate   如果把 :validate 选项设为 true，保存对象时，会同时验证关联对象。该选项的默认值是 false，保存对象时不验证关联    
            对象。   


**has_one has_many关联支持以下选项：**  
:as   :as 选项表明这是多态关联。
:autosave  
:class_name  
:dependent  
:foreign_key  
:inverse_of  
:primary_key    
:source  :source 选项指定 has_many :through 关联的关联源名字。只有无法从关联名种解出关联源的名字时才需要设置这个选项。  
:source_type  
:through  
:validate     


**has_and_belongs_to_many 关联支持以下选项：**  

:association_foreign_key  
:autosave  
:class_name  
:foreign_key  
:join_table   如果默认按照字典顺序生成的默认名不能满足要求，可以使用 :join_table 选项指定。  
:validate  
:readonly    


11. Active Record 数据验证 http://guides.ruby-china.org/active_record_validations.html   
----------------------------------

**一般是验证模型的属性是否正确！**   
为什么要做数据验证？  数据验证能确保只有合法的数据才会存入数据库。(Data validation) assures that legal data can be stored into DB only.  

 **Rails 团队认为，模型层数据验证最具普适性。**  

下列方法会做数据验证，如果验证失败就不会把对象存入数据库：
```
create 
create!  if meets error, throws exception
save
save!    if meets error, throws exception
update
update!  if meets error, throws exception

爆炸方法（例如 save!）会在验证失败后抛出异常。验证失败后，非爆炸方法不会抛出异常，save 和 update 返回 false，create 返回对象本身。 
```

下列方法会跳过验证，不管验证是否通过都会把对象存入数据库，使用时要特别留意。  
```
decrement!
decrement_counter
increment!
increment_counter
toggle!
touch   touch:true in belongs_to  
update_all
update_attribute
update_column
update_columns
update_counters
注意，使用 save 时如果传入 validate: false，也会跳过验证。使用时要特别留意。

save(validate: false)
```

**处理验证错误**  
除了前面介绍的 valid? 和 invalid? 方法之外，Rails 还提供了很多方法用来处理 errors 集合，以及查询对象的合法性。  

```
class Person < ActiveRecord::Base
  validates :name, presence: true, length: { minimum: 3 }
end
 
person = Person.new
person.valid? # => false
person.errors.messages
 # => {:name=>["can't be blank", "is too short (minimum is 3 characters)"]}
 
person = Person.new(name: "John Doe")
person.valid? # => true
person.errors.messages # => {}
```

`errors[]` 
errors[] 用来获取某个属性上的错误消息，返回结果是一个由该属性所有错误消息字符串组成的数组，每个字符串表示一个错误消息。如果字段上没有错误，则返回空数组。  

```
class Person < ActiveRecord::Base
  validates :name, presence: true, length: { minimum: 3 }
end
 
person = Person.new(name: "John Doe")
person.valid? # => true
person.errors[:name] # => []
 
person = Person.new(name: "JD")
person.valid? # => false
person.errors[:name] # => ["is too short (minimum is 3 characters)"]
 
person = Person.new
person.valid? # => false
person.errors[:name]
 # => ["can't be blank", "is too short (minimum is 3 characters)"]
```

`errors.clear`
```
person.errors.clear
person.errors.empty? # => true
```

在存入数据库之前，Active Record 还可以验证模型。模型验证有很多方法，可以检查属性值是否不为空、是否是唯一的，或者没有在数据库中出现过，等等。   

把数据存入数据库之前进行验证是十分重要的步骤，所以调用 create、save、update 这三个方法时会做数据验证，验证失败时返回 false，此时不会对数据库做任何操作。这三个方法都要对应的爆炸方法（create!，save!，update!），爆炸方法要严格一些，如果验证失败，会抛出 ActiveRecord::RecordInvalid 异常。下面是个简单的例子：  
```
class User < ActiveRecord::Base
  validates :name, presence: true
end
 
User.create  # => false
User.create! # => ActiveRecord::RecordInvalid: Validation failed: Name can't be blank

```

12. 数据持久层方法 MODULE ActiveRecord::Persistence::ClassMethods 
-------------------------------------------
`回调` 和 `数据验证` 都和数据持久化方法有密切关系！
```
#B
becomes, becomes!    
becomes : Returns an instance of the specified klass with the attributes of the current record. This is mostly useful in relation to single-table inheritance structures where you want a subclass to appear as the superclass.  
render partial: @client.becomes(Company) to render that instance using the companies/company partial instead of clients/client.
becomes! :  The old instance's sti column value will be changed too

#D
decrement, decrement!, delete, destroy, destroy!, destroyed?

decrement: (它会跳过回调(不回调)，但是会进行数据验证)
Initializes attribute to zero if nil and subtracts the value passed as by (default is 1). The decrement is performed directly on the underlying attribute, no setter is invoked. Only makes sense for number-based attributes. Returns self.

decrement! 它会跳过数据验证（不数据验证），但是会回调 

delete 它会跳过回调（在事务中不会回调），但是会进行数据验证。  

destroy, destroy! 和delete不同的地方在于，destroy, destroy! 会在事务中进行回调，并且他们三都会进行数据验证。
destroy, destroy!的不同在于，destroy! 是爆炸方法， 遇到错误raise exception, 验证失败或回调失败，事务回滚。
而 destroy 验证失败或回调失败仅会返回false

#I
increment, increment! 同decrement一样

#N
new_record? （判断是否已存入数据库,没存入返回真）
Returns true if this object hasn't been saved yet – that is, a record for the object doesn't exist in the database yet; otherwise, returns false.

#P
persisted?  （判断是否已存入数据库,存入返回真）  
Returns true if the record is persisted, i.e. it's not a new record and it was not destroyed, otherwise returns false.

#R
reload
Reloads the record from the database.
This method finds record by its primary key (which could be assigned manually) and modifies the receiver in-place:

account = Account.new
# => #<Account id: nil, email: nil>
account.id = 1
account.reload

#S
save, save!

#T
toggle, toggle!, touch

toggle  数据验证， 不回调
toggle! 不数据验证， 会回调

touch: 不数据验证 , after_touch, after_commit and after_rollback callbacks are executed!
Saves the record with the updated_at/on attributes set to the current time. Please note that no validation is performed and only the after_touch, after_commit and after_rollback callbacks are executed.

#U
update, update!, update_attribute, update_attributes, update_attributes!, update_column, update_columns
update_attributes, update_attributes! 是 update, update! 的alias.

@department = Department.find(params[:id])
@department.update_attributes(params[:department]) #整个对象！

update_attribute(name, value)
update_column(name, value)

不进行数据验证的方法：
update_all
update_attribute
update_column
update_columns
update_counters

不进行回调的方法：
update_column
update_columns
update_all
update_counters
```

13. 回调 http://guides.ruby-china.org/active_record_callbacks.html
---------------------------------------------------------------
**回调可以在对象的状态改变之前或之后触发指定的逻辑操作。**     
对数据进行持久化操作时，可以调用钩子方法回调（回调方法可以在 Active Record 对象创建、保存、更新、删除、验证或从数据库中读出时[find,find_by,take,all... ]执行。），rails 提供的钩子主要有：  
```
#创建对象：  
before_validation
after_validation

before_save
around_save
after_save

before_create
around_create
after_create


#更新对象：  
before_validation
after_validation
-------------
before_save
around_save  
around_* callbacks are invoked before the action, then when you want to invoke the action itself, you yield to it, then continue execution. That's why it's called around

The order goes like this: before, around, after.

So, a typical around_save would look like this:

def around_save
   #do something...
   yield #saves
   #do something else...
end
after_save
---------------
before_update
around_update
after_update


#销毁对象：
before_destroy
around_destroy
after_destroy

after_initialize 
after_initialize 回调在 Active Record 对象初始化时执行，包括直接使用 new 方法初始化和从数据库中读取记录。after_initialize 回调不用直接重定义 Active Record 的 initialize 方法。

after_find 
after_find 回调在从数据库中读取记录时执行。如果同时注册了 after_find 和 after_initialize 回调，after_find 会先执行。
after_find 回调由以下查询方法触发执行： 
all
first
find
find_by
find_by_*
find_by_*!
find_by_sql
last

after_touch 

下面的方法会触发执行回调：
create      执行create回调
create!     执行create回调
decrement!  执行update回调
destroy     执行destory回调
destroy!    执行destory回调
destroy_all 执行destory回调
increment!  执行update回调
save        执行save回调
save!       执行save回调
save(validate: false)  执行save回调
toggle!
update_attribute  执行update回调
update            执行update回调
update!           执行update回调
valid?            执行validation回调

#跳过回调 
decrement
decrement_counter
delete
delete_all
increment
increment_counter
toggle
touch
update_column
update_columns
update_all
update_counters

#终止执行
在模型中注册回调后，回调会加入一个执行队列。这个队列中包含模型的数据验证，注册的回调，以及要执行的数据库操作。

整个回调链包含在一个事务中。如果任何一个 before_* 回调方法返回 false 或抛出异常，整个回调链都会终止执行，撤销事务；而 after_* 回调只有抛出异常才能达到相同的效果。

ActiveRecord::Rollback 之外的异常(其他异常)在回调链终止之后，还会由 Rails 再次抛出。抛出 ActiveRecord::Rollback 之外的异常，可能导致不应该抛出异常的方法（例如 save 和 update_attributes，应该返回 true 或 false）无法执行。
```

回调体可以是一个`块` 或 `方法`   
```
class Employee < ActiveRecord::Base
  belongs_to :company, touch: true
  after_touch do
    puts 'An Employee was touched'
  end
end

class Company < ActiveRecord::Base
  has_many :employees
  after_touch :log_when_employees_or_company_touched
 
  private
  def log_when_employees_or_company_touched
    puts 'Employee/Company was touched'
  end
end

after_commit 和 after_rollback 回调确保模型的创建、更新和销毁等操作在事务中完成。如果这两个回调抛出了异常，会被忽略(因为回调链已经完成任务！)，因此不会干扰其他回调。因此，如果回调可能抛出异常，就要做适当的补救和处理。

after_commit :delete_picture_file_from_disk, on: [:destroy] 
:on 选项指定什么时候出发回调。如果不设置 :on 选项，每各个操作都会触发回调!

#条件回调
和数据验证类似，也可以在满足指定条件时再调用回调方法。条件通过 :if 和 :unless 选项指定，选项的值可以是 Symbol、字符串、Proc 或数组。:if 选项指定什么时候调用回调。如果要指定何时不调用回调，使用 :unless 选项。  

class Order < ActiveRecord::Base
  before_save :normalize_card_number, if: :paid_with_card?
end

class Order < ActiveRecord::Base
  before_save :normalize_card_number,
    if: Proc.new { |order| order.paid_with_card? }
end

回调的多重条件
注册条件回调时，可以同时使用 :if 和 :unless 选项：
class Comment < ActiveRecord::Base
  after_create :send_email_to_author, if: :author_wants_emails?,
    unless: Proc.new { |comment| comment.post.ignore_comments? }
end
```

Action Controller http://guides.ruby-china.org/action_controller_overview.html
------------------------------------------------------
本文介绍控制器的工作原理，以及控制器在`程序请求周期`内扮演的角色。  

What is the effect about Controller in rails ?  
The controller is in charge of parsing requests. Action Controller 会代为处理大多数底层工作，使用易懂的约定，让整个过程清晰明了.  

在大多数按照 REST 规范开发的程序中，控制器会接收请求（开发者不可见），从模型中获取数据，或把数据写入模型，再通过视图生成 HTML。如果控制器需要做其他操作，也没问题，以上只不过是控制器的主要作用。  

**Rails 控制器的命名习惯是，最后一个单词使用复数形式. 控制器的命名习惯和模型不同，模型的名字习惯使用单数形式。**  

1. Methods and Actions  
程序接到请求时，路由决定运行哪个控制器和哪个动作，然后创建该控制器的实例，运行和动作同名的方法。  
只有公开方法才被视为动作。所以最好减少对外可见的方法数量，例如辅助方法和过滤器方法。  

2. Parameters  
在控制器的动作中，往往需要获取用户发送的数据，或其他参数。在网页程序中参数分为两类。第一类随 URL 发送，叫做“请求参数”，即 URL 中 ? 符号后面的部分。第二类经常成为“POST 数据”，一般来自用户填写的表单。之所以叫做“POST 数据”是因为，只能随 HTTP POST 请求发送。Rails 不区分这两种参数，在控制器中都可通过 params Hash 获取：  

  two types of parameters : 
  (1)  URL 中 ? 符号后面的部分。 
  (2)  POST 数据 

GET /clients?ids[]=1&ids[]=2&ids[]=3  ==> 此时，params[:ids] 的值是 ["1", "2", "3"]。 `注意，参数的值始终是字符串，Rails 不会尝试转换类型。`  

注意，params Hash 其实是 `ActiveSupport::HashWithIndifferentAccess` 的实例，虽和普通的 Hash 一样，但键名使用 Symbol 和字符串的效果一样。  

2.1 JSON parameters  
开发网页服务程序时，你会发现，接收 JSON 格式的参数更容易处理。如果请求的 Content-Type 报头是 application/json，Rails 会自动将其转换成 params Hash，按照常规的方法使用：  
如果发送如下的 JSON 格式内容： 
```
{ "company": { "name": "acme", "address": "123 Carrot Street" } }
```
得到的是 params[:company] 就是 { "name" => "acme", "address" => "123 Carrot Street" }。  

2.2 route parameters  
params Hash 总有 :controller 和 :action 两个键，但获取这两个值应该使用 controller_name 和 action_name 方法。路由中定义的参数，例如 :id，也可通过 params Hash 获取。例如，假设有个客户列表，可以列出激活和禁用的客户。我们可以定义一个路由，捕获下面这个 URL 中的 :status 参数：  
```
get '/clients/:status' => 'clients#index', foo: 'bar'
```
在这个例子中，用户访问 /clients/active 时，params[:status] 的值是 "active"。同时，params[:foo] 的值也会被设为 "bar"，就像通过请求参数传入的一样。`params[:action] 也是一样，其值为 "index"`。  

3. sessions & cookies  
程序中的每个用户都有一个会话（session），可以存储少量数据，在多次请求中永久存储。会话只能在控制器和视图中使用，可以通过以下几种存储机制实现：  
```
ActionDispatch::Session::CookieStore：所有数据都存储在客户端
ActionDispatch::Session::CacheStore：数据存储在 Rails 缓存里
ActionDispatch::Session::ActiveRecordStore：使用 Active Record 把数据存储在数据库中（需要使用 activerecord-session_store gem）
ActionDispatch::Session::MemCacheStore：数据存储在 Memcached 集群中（这是以前的实现方式，现在请改用 CacheStore）
```

`所有存储机制都会用到一个 cookie`，存储每个会话的 ID（必须使用 cookie，因为 Rails 不允许在 URL 中传递会话 ID，这么做不安全）。
> http://stackoverflow.com/questions/2588241/rails-sessions-current-practices 

大多数存储机制都会使用这个 ID 在服务商查询会话数据，例如在数据库中查询。不过有个例外，即默认也是推荐使用的存储方式 CookieStore。CookieStore 把所有会话数据都存储在 cookie 中（如果需要，还是可以使用 ID）。CookieStore 的优点是轻量，而且在新程序中使用会话也不用额外的设置。cookie 中存储的数据会使用密令签名，以防篡改。cookie 会被加密，任何有权访问的人都无法读取其内容。（`如果修改了 cookie，Rails 会拒绝使用。`）  

如果想使用其他的会话存储机制，可以在 config/initializers/session_store.rb 文件中设!  

3.1 Obtain session  
`会话是惰性加载的，如果不在动作中获取，不会自动加载。因此无需禁用会话，不获取即可。`  
要想把数据存入会话，像 Hash 一样，给键赋值即可：  
```
class LoginsController < ApplicationController
  # "Create" a login, aka "log the user in"
  def create
    if user = User.authenticate(params[:username], params[:password])
      # Save the user ID in the session so it can be used in
      # subsequent requests
      session[:current_user_id] = user.id
      redirect_to root_url
    end
  end
end
```  

要从会话中删除数据，把键的值设为 nil 即可：  
```
class LoginsController < ApplicationController
  # "Delete" a login, aka "log the user out"
  def destroy
    # Remove the user id from the session
    @_current_user = session[:current_user_id] = nil
    redirect_to root_url
  end
end
```

4. Filter 过滤器
过滤器（filter）是一些方法，在控制器动作运行之前、之后，或者前后运行。   
`过滤器会继承，如果在 ApplicationController 中定义了过滤器，那么程序的每个控制器都可使用。`  
**前置过滤器有可能会终止请求循环。** 前置过滤器经常用来确保动作运行之前用户已经登录。这种过滤器的定义如下：  
```
class ApplicationController < ActionController::Base
  before_action :require_login
 
  private
 
  def require_login
    unless logged_in?
      flash[:error] = "You must be logged in to access this section"
      redirect_to new_login_url # halts request cycle
    end
  end
end     
```  


Rails router http://guides.ruby-china.org/routing.html
-------------------------------------------------------

**限制生成的路由**  
默认情况下，Rails 会为每个 REST 路由生成七个默认动作（index，show，new，create，edit，update 和 destroy）对应的路由。你可以使用 :only 和 :except 选项调整这种行为。:only 选项告知 Rails，只生成指定的路由：    
```
resources :photos, only: [:index, :show]  #此时，向 /photos 能发起 GET 请求，但不能发起 POST 请求（正常情况下由     create 动作处理）。

resources :photos, except: :destroy   #此时，Rails 会生成除 destroy（向 /photos/:id 发起的 DELETE 请求）之外的所有常规路由。
```

**HTTP 方法约束**  
一般情况下，应该使用 get、post、put、patch 和 delete 方法限制路由可使用的 HTTP 方法。如果使用 match 方法，可以通过 :via 选项一次指定多个 HTTP 方法：  
```
match 'photos', to: 'photos#show', via: [:get, :post]  
```

