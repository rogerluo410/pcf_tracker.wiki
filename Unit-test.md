** --unit test**  
<1>Add rspec-rails to both the :development and :test groups in the Gemfile:  
`group :development, :test do`  
  `gem 'rspec-rails', '~> 2.0'`  
`end`  
Download and install by running:  
`bundle install`  

<2>Initialize the spec/ directory (where specs will reside) with:  
`rails generate rspec:install`  
To run your specs, use the rspec command:  
`bundle exec rspec`  

# Run only model specs  
`bundle exec rspec spec/models`  

# Run only specs for AccountsController  
`bundle exec rspec spec/controllers/accounts_controller_spec.rb`  

--Before test :  
`rake db:test:prepare`  
`rake RAILS_ENV=production db:schema:load`  
--Change environment:   
`rails console`  
Loading development environment (Rails 3.2.13)  
1.9.3-p484 :001 > Rails.env  
=> "development"   
1.9.3-p484 :004 > quit  
# RAILS_ENV=production rails console   
Loading production environment (Rails 3.2.13)  
1.9.3-p484 :001 > Rails.env  
=> "production"  
 

#Testing steps for Pcf_Tracker  

#1.git pull latest code  

#2.bundle install  

#3.run script 'build_test.sh'   
   command:  ./build_test.sh   
     
#4 see coverage at ./pcf_scotzilla/Pcf_Tracker/coverage/index.html   