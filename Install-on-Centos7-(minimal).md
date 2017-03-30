**Start by doing the usual updating/upgrading and then installing all dependencies**

`sudo yum update && sudo yum upgrade`\
`sudo yum install -y wget openssl-devel readline-devel zlib-devel gdbm-devel bzip2 git git-core zlib zlib-devel gcc-c++ patch readline readline-devel libyaml-devel openssl-devel make bzip2 autoconf automake libtool bison curl sqlite-devel`\
`sudo yum groupinstall "Development tools"`\
`sudo yum -y install epel-release`

**As the user which will run the RUBY application, run the following**
* Setting up rbenv\
`git clone git://github.com/sstephenson/rbenv.git .rbenv`\
`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile`\
`echo 'eval "$(rbenv init -)"' >> ~/.bash_profile`\
`exec $SHELL`

* Unpacking Ruby\
`git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`\
`echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bash_profile`\
`exec $SHELL`\
`sudo reboot now`

**Install Ruby as required (v2.3.1 at the time of writing)**\
`rbenv install -v 2.3.1`\
`rbenv global 2.3.1`

**Disable generating documentation for each gem (optional)**\
`echo "gem: --no-document" > ~/.gemrc`

**Install Bundler**\
`gem install bundler`

**Install Rails (I used v4.2.6 - Not sure if it will work with 5.x... TBC)**\
`gem install rails -v 4.2.6`

**Re-shim rbenv**\
`rbenv rehash`

**Install nodejs and bower**\
`sudo yum install nodejs`\
`sudo npm install -g bower`

**Install PostgreSQL (>=9.4)**\
*You can choose a different version by going to [https://yum.postgresql.org/](https://yum.postgresql.org/) and getting the link to the repo\
`sudo rpm -Uvh https://yum.postgresql.org/9.4/redhat/rhel-7-x86_64/pgdg-centos94-9.4-3.noarch.rpm`\
`sudo yum update`\
`sudo yum install postgresql94-server postgresql94-contrib postgresql94-devel`

`sudo /usr/pgsql-9.4/bin/postgresql94-setup initdb`\
`sudo systemctl enable postgresql-9.4`\
`sudo systemctl start postgresql-9.4`

*If you have ufw installed run the below commands\
`###sudo firewall-cmd --permanent --add-port=5432/tcp`\
`###sudo firewall-cmd --permanent --add-port=80/tcp`\
`###sudo firewall-cmd --reload`

*Set SElinux\
`sudo setsebool -P httpd_can_network_connect_db 1`

`sudo su -`\
`su - postgres`\
`psql`\
`CREATE EXTENSION adminpack;`\
`\password postgres`\
`* insert password twice`\
`\q`

`sudo vi /var/lib/pgsql/9.4/data/pg_hba.conf #-> change local/all method from peer/ident to md5`\
`sudo systemctl restart postgresql-9.4`

**Git-Clone Catarse**\
`cd ~`
* Use the master repo if you just want to "run it":\
`git clone https://github.com/catarse/catarse.git`
* Use your own forked repo if you want to run a dev instance and maybe help the project with a pull request one day:\
Go to [Catarse](https://github.com/catarse/catarse/) repository and click on **Fork**\
`git clone https://github.com/YOUR_USERNAME/catarse.git`\
`cd catarse`

**Create Catarse DB config file**\
`cp config/database.sample.yml config/database.yml`\
`sudo vi config/database.yml #with your settings/username`

**Install gems**\
`bundle config build.pg --with-pg-config=/usr/pgsql-9.4/bin/pg_config`\
`bundle install`\
`bower install`\
`rake db:create db:migrate db:seed`

**Configure DB API server**\
`bundle exec rails console`\
`CatarseSettings[:api_host] = "http://localhost:3004"`\
*^ Server URL\
`CatarseSettings[:jwt_secret] = "gZH75aKtMN3Yj0iPS4ToroNZUuTwjAzZr9C"`\
*^ Modify key!

**Instal PostgreREST**\
`cd ..`\
`wget https://github.com/begriffs/postgrest/releases/download/v0.3.2.0/postgrest-0.3.2.0-centos.tar.xz`\
`tar xf postgrest-0.3.2.0-centos.tar.xz`\
`./postgrest`\
^ Test executable\
`./postgrest postgres://postgrest@localhost/catarse_development -a anonymous --jwt-secret gZH75aKtMN3Yj0iPS4ToroNZUuTwjAzZr9C -s 1 -p 3004`

**Open new session and run Rails**\
`rails server -b 0.0.0.0`

## Enhorabuena! - Navigate to http://hostname:3000