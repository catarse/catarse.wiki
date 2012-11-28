Here's a complete breakdown of Installing Catarse on Ubuntu 11.10 using a VMWare Fusion on Mac OSX Lion. This installation has been tested a few times with several blank VMWare Ubuntu VM's while creating this post. This may or may not work on other versions of Ubuntu or Debian. Your mileage will vary.

_**NOTE: You need to know some linux commands and be familiar with Rails. Google is your friend!**_

## Download and Install Ubuntu
* Download a Ubuntu 11.10 i386 or amd64 server .iso from [http://mirrors.melbourne.co.uk/ubuntu-releases/oneiric/](http://mirrors.melbourne.co.uk/ubuntu-releases/oneiric/)
* Install and fire up your Ubuntu 11.10 VM in VMWare - I've used the basic settings: 1GB RAM and 20GB Hardrive. I'd share the desktop and home folder too.
* Login and open Terminal
* Edit "Profile Preferences"
* Click Title and Command Tab at top and check  
`Run command as login shell`
* Close Profile Preferences

## Update Ubuntu and Install Ruby & RVM with Dependencies:
* Update Ubuntu   
`sudo apt-get update`
* Upgrade Ubuntu   
`sudo apt-get upgrade`
* Install Ruby and RVM essential dependencies:  
`sudo apt-get install curl build-essential libssl-dev zlib1g zlib1g-dev imagemagick libmagickwand-dev rubygems postgresql`
`sudo apt-get install openssl libreadline6 libreadline6-dev git-core libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev`
`sudo apt-get install autoconf libc6-dev libncurses-dev automake libtool bison subversion libpq-dev postgresql-server-dev-all`    
Moreover, you need a JavaScript Runtime, e.g. node.js but there are more options, see : <https://github.com/sstephenson/execjs>    
And you need the unaccent extension for postgresql.    
`sudo apt-get install postgresql-contrib nodejs`    
* Download and install RVM and Rails:  
`curl -L get.rvm.io | bash -s stable --rails`  
If the above URL doesn't work to download the latest RVM, try the alternative command below:  
`curl -L https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer | bash -s stable --rails`  
WARNING : this will fill your `.rvm` directory with more than 300MB of stuff. 
* Type:
`source ~/.rvm/scripts/rvm`  
* _NOTE: RVM will install version 1.93+ - You MUST type source ~/.rvm/scripts/rvm in EVERY terminal instance to use RVM_  
Alternatively, you can add or edit your ~/.bash_profile in order to use the simple command "rvm":  
* Add or edit your ~/.bashrc. Type:  
`cd ~`   
`sudo nano .bashrc`   
* Insert the following code into ~/.bashrc GoTo  
[Add RVM to .bashrc](http://pastebin.com/c5BUuzFN)  
* Exit Nano. Type:  
`Ctrl-x`  
`Yes`(x2)   
* Install Ruby version to match Catarse script:  
`rvm install ruby-1.9.2-p290`
If it complains that you need to install ruby-rvm package, then you need to reconfigure the terminal to Run command as login shell (see above) or you need to run: `/bin/bash --login`
* Use ruby-1.9.2-p290 as default:  
`rvm use ruby-1.9.2-p290 --default`

## Install and Configure Catarse
* Download Catarse:  
`git clone https://github.com/danielweinmann/catarse.git` (for master)  

* Enter into Catarse directory:  
`cd catarse` (or alternate branch)
* A notice will come up: **Do you wish to trust this .rvmrc file? (~/catarse/.rvmrc)**  
`yes`
* Create Catarse Gemset:  
`rvm gemset create catarse`
* Install the PostgreSQL gem:  
`gem install pg`
* Copy database settings to new .yml file:  
`cd config`  
`cp database.sample.yml database.yml`
* Edit the new .yml file:  
`sudo nano database.yml`
* Change the database entires:  
    adapter: postgresql  
    encoding: utf-8  
    database: catarse_development  
    pool: 5  
    username: current-catarse-username  
    password: 'database_user_password'  
    host: localhost  
    port: 5432  
* _NOTE: Remember the database name, current-catarse-username and password that you entered!!_  

### Catarse Development Branch  
If you are wanting to work on the Development branch of Catarse, try this. From the catarse directory:  
`git checkout -b origin/develop`  
  
* NOTE: Although many tests are passing on it, the Development branch is still fairly unstable in some areas and represents the bleeding edge of Catarse.. There are some dependency changes. You'll need to use Ruby-1.9.2-p320:  
`rvm install ruby-1.9.2-p320`  
`rvm use ruby-1.9.2-p320 --default`  
    
* Also during bundle install, you'll run into a Curl error with installing the Curb 0.8.0 gem. To fix this run:
`sudo apt-get install libcurl4-gnutls-dev`  
`gem install curb`  
`bundle install`

## Install and Setup PostgreSQL Database:  
* Create PostgreSQL Database User:  
`sudo -u postgres createuser -D -P your-current-catarse-username`  
Enter password TWICE | Yes to SuperUser
* Create Database:  
`sudo -u postgres createdb -O your-current-catarse-username your-database` (catarse_development)
* Change DB Hash:  
`cd /`  
`sudo nano /etc/postgresql/9.1/main/pg_hba.conf`
* Change this line only:  
`local  all   all  peer`
To this:  
`local  all   all  md5`  
* Restart PostgreSQL:  
`sudo service postgresql restart`
* Check login:  
`psql -d your-database -U your-current-catarse-username -W`  
Enter PASSWORD  
If you are logged into the PostgreSQL prompt, you are connected!
* Quit PostgreSQL:  
type:`\q`  

## Update Bundle and Start Catarse 

* Change /catarse/Gemfile:  
`cd ~/catarse` (or your current branch folder)  

* Update the Catarse Gem bundle: 
`bundle install`  

* Migrate the database:  
`bundle exec rake db:migrate`   

* Seed your database, Catarse uses the `db/seeds.rb` file to bootstrap the categories and notification types. To create your own categories go ahead and change this file. After that you can run:  
`bundle exec rake db:seed`

* \(outdated\) : Start the Catarse application 
 \(outdated\) `bundle exec unicorn -p 3000`  
_When "worker=0 ready" appears, you can leave the Terminal window open_
* "we removed the unicorn from the bundle in the last version. We are considering going back to it.
For now just type    `rails s`   to start the Catarse application "

* Open a browser to:  
`http://localhost:3000`  

* Alternatively you can find your Ubuntu IP Address and ever that in a browser on your regular desktop outside of VM Ware:    
`http://192.168.1.255:3000`  

## Signup and Sign in to User and Admin Sections
* Sign up and Sign in using Google or Facebook  
Grant permissions when presented
* Go back to VMWare, and in the running terminal, **STOP** your current unicorn session:    
Type `ctrl-c`  
Type `rails c`  
* Choose your newly created user:  
Type `u = User.first`
* Make your new login the Admin User:  
Type `u.update_attribute :admin, true`
* Exit Rails:  
Type `exit`
* Restart catarse:  
`bundle exec unicorn -p 3000`  
_When "worker=0 ready" appears you can refresh your browser_  
* Go to the Admin Dashboard:
`http://localhost:3000/en/admin`  
* Choose "Categories" from the top
* Choose "New category" button from top right
* Add new category information and save the new category  
Browse around the admin Dashboard if you feel like it.  
* When you're ready, go to:  
`http://192.168.231.135:3000/en/projects/new`  
* Create your new project   
_Be sure to have a Vimeo video link available_  
_Submit your finished project_  

## Approve The New Project (USE THIS FIX UNTIL THE PROJECT GETS UPDATED)    
* In a NEW terminal window, type:  
`cd catarse/app/admin`  
* Edit the Administrator interface for your Projects. Type:   
`sudo nano projects.rb` 
* Enter the following additional code in the matching places:  
* Near the Top of the code:  
  
> filter :visible  
> filter :recommended  
> filter :home_page  
  
* And down Below:  
> f.input :visible  
> f.input :recommended  
> f.input :home_page  

* Save and close. Type:  
`Ctrl-X`  
`Enter` Twice  
* Go to your Catarse Administration section and edit your project (make sure you're logged in):  
`http://localhost:3000/admin/projects`  
* Choose **"EDIT"**  
* Scroll to the bottom and check **"Visible", "Recommended" "Home page", and "Can Finish"**  
* Click **"Update Project"**  
* Refresh Your Catarse Homepage  
`http://localhost:3000/`  

The above should get you started using Catarse locally, and in as minimal time as possible. This tutorial has not been tested in other flavors of *nix..CentOS, fedora, redHat and even Debian will all need their own modifications so be prepared!  
Thanks to Daniel, Jorge Guberte and Relsi Hur Maron and everyone else for their incredible contributions to the Catarse project and for their work on the getting started documentation. If anything doesn't work..reply in the forum and I'll change it up..