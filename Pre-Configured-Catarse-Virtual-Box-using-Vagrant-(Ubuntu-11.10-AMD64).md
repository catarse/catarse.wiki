# Catarse development ready Virtual Box container.  
To make things very easy for new developers exploring the Catarse Crowdfunding platform, I've created a ready made Ubuntu 11.10 VM to be used in conjunction with Vagrant and Virtual Box. Both free, open source and easy to configure.  
  
The VM has been configured with all the Catarse dependencies, RVM, Ruby and Gems to load a basic localhost testing version. Using this method, you will be up and running in under 20 minutes (including download time, depending on your internet speed).  

**_NOTE: There are two SEPARATE vagrant/catarse configured VM's that can be installed. One for the Master Branch and one for the develop branch. If you want to test bot, it is suggested to install them each separately in their own directory and in a different process._**

_**NOTE #2: You need to know some linux commands and be familiar with Rails. Google is your friend!**_

Lets get started.  

## FOR MAC AND LINUX USERS  
* Vagrant (download and install a version for your computer's OS. The following will assume Mac OSX) Vagrant is a VM tool to allow developers to create, destroy and alter ready made instances of Virtual Box containers.  
[http://downloads.vagrantup.com/tags/v1.0.3](http://downloads.vagrantup.com/tags/v1.0.3)  

* Virtual Box (download and install a version for your computer's OS. The following will assume Mac OSX)  
[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)  

## FOR WINDOWS USERS  
Really Easy! You will use Chocolately, the Windows package manager to install. You will need Windows .Net Framework 4 to get started: [http://www.microsoft.com/en-us/download/details.aspx?id=17851](http://www.microsoft.com/en-us/download/details.aspx?id=17851)  
  
* After downloaded and installed, open a command Prompt and type:  
`cd c:\`  
  
* Download and install Chocolately. From the C:\ prompt:  
`C:\> @powershell -NoProfile -ExecutionPolicy unrestricted -Command "iex ((new-object net.webclient).DownloadString`
`('http://bit.ly/psChocInstall'))"&& SET PATH=%PATH%;%systemdrive%\chocolatey\bin`
  
* Close and reopen your Command Shell, then install Vagrant w/ dependencies. From C:\ prompt:  
`cinst Vagrant.install`  
  
Wait until, VirtualBox, Vagrant, and Putty are installed. Feel Free to browse [http://chocolatey.org](http://chocolatey.org) for more info.  

# Create and Initialize Your New Catarse VM
After programs are downloaded and installed on your system, OPEN a new Terminal or Windows Command Prompt instance:    
* Create a Vagrant Host Folder:  
`sudo mkdir catarse_vagrant`  
**(Windows)**  
`mkdir catarse_vagrant`   
`cd catarse_vagrant` 
  
* Install the Vagrant Guest Additions (**DO NOT RUN THIS FOR WINDOWS**):  
`vagrant gem install vagrant-vbguest`  

## Install Catarse MASTER branch
* Download and initialize the Catarse Ubuntu VM:  
`vagrant box add Ubuntu_11.10_amd64-Catarse-Master http://www.knostic.org/downloads/vm/Ubuntu_11.10_amd64-Catarse-Master.box`  
(Grab a cup of Coffee while your VM downloads)  
  
* When it's finished downloading, initialize your VM and load it into Virtual Box:  
`vagrant init Ubuntu_11.10_amd64-Catarse-Master`  
`vagrant up`  

## Install Catarse DEVELOP branch
* Download and initialize the Catarse Ubuntu VM:  
`vagrant box add Ubuntu_11.10_amd64-Catarse-Develop http://www.knostic.org/downloads/vm/Ubuntu_11.10_amd64-Catarse-Develop.box`  
(Grab a cup of Coffee while your VM downloads)  
  
* When it's finished downloading, initialize your VM and load it into Virtual Box:  
`vagrant init Ubuntu_11.10_amd64-Catarse-Develop`  
`vagrant up` 

### Continue Installation
* Virtual Box will start and configure your new container. During configuration, you'll be asked to choose a "Bridged Network Device" for the container to connect to.  
If your host computer is on a wireless connection, choose 1. Wireless  
If your host computer is on a wired ethernet connection, choose 2. Ethernet  
  
* The VM will take a moment to start.  
  
* SSH into your new VM:  
* Open a NEW terminal instance  
`cd ~/catarse_vagrant`  
`vagrant ssh`  

* Your .bashrc is configured to run the RVM path automatically. But in case there are any problems:  
`source .bashrc`  

* At the start of your SSH session, some server information will appear. Make a note of your IP address for eth1  
  
* Your VM  **command prompt** will look like:  
`$vagrant@ubuntu-oneiric:`  
  
* Change into the Catarse application and run Catarse. At the VM command prompt type:  
`cd catarse`  
then  
`bundle exec unicorn -p 3000`  
  
The Unicorn server if fully initialized when you see:  
**Ready at Worker = 0**  

* Open web browser on your host computer and enter the IP address you noted above:  
`http://Your-VM-ipAddress:3000`  
eg; http://192.168.1.19:3000  
  
And your local version of Catarse will fire up!  

# Test and Develop
* From here you can continue to test and develop your application. Here are some details that are preset in the Catarse Ubuntu Server VM:  

* Catarse database.yml:  
> Database: catarse_development  
> Username: catarse  
> Password: password!  
  
* Ubuntu Users:  
> User: vagrant  
> Password: vagrant  
_Sudo is auto configured for this account for use without password._  

* Vagrant Commands - Vagrant acts as a command line tool to control your Virtual Box Catarse VM container. You can run vagrant from any folder on your system as it was added to your PATH on installation. This means you can have two or more versions of Catarse running Vagrant in different folders (catarse_master, catarse_development), each creating a different VM and running in it's own environment. If you mess up a VM or decide toremove a VM, simpy destroy the VM and create a new one.  

* Initialize a VM:  
`vagrant init`  
  
* Start a VM:  
`vagrant up`  
  
* Shutdown a VM:  
`vagrant halt`  
`vagrant suspend`  
  
* Erase a VM:  
`vagrant destroy`  
 
### The container creates a barebones Catarse install from either the Master branch or the Develop branch. Once installed, be sure to do a Git revision merge to update to the latest.

Next steps:  
## Signup and Sign in to User and Admin Sections  
* Sign up and Sign in using Google or Facebook    
Grant permissions when presented  
* Go back to your running Vagrant Catarse terminal, and **STOP** your current unicorn session:    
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
`http://Your-VM-ipAddress:3000/en/admin`  
* Choose "Categories" from the top
* Choose "New category" button from top right
* Add new category information and save the new category  
Browse around the admin Dashboard if you feel like it.  
* When you're ready, go to:  
`http://Your-VM-ipAddress:3000/projects/new`  
* Create your new project   
_Be sure to have a Vimeo video link available_  
_Submit your finished project_  
* You need to approve the new project:  
`http://Your-VM-ipAddress:3000/projects/pending`  
* Click "Visible", "Recommended", "Homepage" and "Can Finish"  
* Click "Explore The Projects" at the top 

Go to admin/projects rb
sudo nano projects.rb
* Enter the following additional code in the matching places:  
* Near the Top of the code:   
> filter :visible  
> filter :recommended  
> filter :home_page  
  
* And down Below:   
> f.input :visible  
> f.input :recommended  
> f.input :home_page 

Ctrl-x

* Go to **http://Your-VM-ipAddress:3000/admin/projects**

* Find your project and click "Edit"

* Scroll down and check "Visible", "recommended" "Home page", and "CaFinish"

* Click update project
* Refre browser home page  

## Resources:  
The above was tested and configured on a Mac OSX Lion machine. Your mileage will vary. If you have problems you can try some answers in these places:  
Vagrant:  
[Vagrant Google Group](https://groups.google.com/forum/?fromgroups#!forum/vagrant-up)  
[Vagrant Documentation](http://vagrantup.com/docs/index.html)  
[Alternative Plain Vagrant Bo
s](http://www.vagrantbox.es/)  
  
Catarse:  
[Catarse Google Group](https://groups.google.com/forum/?fromgroups#!forum/catarse-dev)