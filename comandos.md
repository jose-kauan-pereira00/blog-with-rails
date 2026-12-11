rails new blog rails -d postgresql --skip-turbolinks
bundle add bootstrap

bundle add dartsass-rails

./bin/rails dartsass:install

./bin/rails server

./bin/rails db:create

rails g scaffold post title author body:text

ails g model comment post:references author body:text

rails db:migrate

 bin/rails db:prepare
