Follow the steps bellow to install Catarse from a fresh OS X install.
* Clone the project 

    `$ git clone https://github.com/catarse/catarse.git`

* Install Homebrew

    `$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”`

* Install Postgres with homebrew

    `$ brew install postgres`

* Start Postgres server

    `$ postgres -D /usr/local/var/postgres`
* Create the database

    `$ createdb catarse_development`
* Install ruby with rbenv

    `$ brew install rbenv ruby-build`

    `$ rbenv install 2.2.3`
* Use ruby from rbenv by default, add to ~/.bash_profile: 

    ```export PATH="$HOME/.rbenv/bin:$PATH"
     eval "$(rbenv init -)”```
* Install rails

    `$ gem install rails`
* Install other dependencies

    `$ brew install node`

    `$ npm install -g bower`

    `$ sudo gem update —system`

    `$ brew install redis`

    `$ brew install imagemagick`

* Inside catarse directory run

    `$ npm install`

  
* Create database config file

    `$ cp config/database.sample.yml config/database.yml`
* Install gems

    `$ bundle install`
* Create database user

    `$ psql catarse_development`

    `create role postgres with superuser login;`

    `create role anonymous nologin;`
* Run migrations

    `$ rake db:migrate`

    `$ rake db:seed`

* Get latest version of postgREST from https://github.com/begriffs/postgrest

* Star postgREST server

    `$ ./postgrest-0.2.11.1 -d catarse_development -U postgres --db-pass password -a anonymous -p 3004 --db-pool 10 --jwt-secret foobar`

* Configure api_host

    `$ rails c`

    `CatarseSettings[:api_host] = 'http://localhost:3004'`