# Heroku Deployment Guide  

Deployment of a Catarse app to Heroku requires a few tweaks to be successful.

###### clone [catarse](http://github.com/catarse/catarse) repository into you machine

```
$ git clone git@github.com:catarse/catarse.git
$ cd catarse
```

###### install [heroku toolbet](https://toolbelt.heroku.com/) and create the heroku application
```
$ heroku create my-catarse-app
```
heroku create will add a heroku origin into local repository

###### put basic dependency add-ons

```
$ heroku addons:create redistogo -a my-catarse-app
$ heroku addons:create newrelic -a my-catarse-app
$ heroku addons:create zerigo_dns -a my-catarse-app
$ heroku addons:create scheduler:standard -a my-catarse-app

optional:
$ heroku addons:create papertrail -a my-catarse-app
$ heroku addons:create ssl:endpoint -a my-catarse-app 
(^ for SSL, paid service)
```
for documentation on the dependencies take a look on [required plugins](https://github.com/catarse/catarse/wiki/Heroku-Needed-Plugins)

###### database
Prefer use RDS because Heroku Postgres does not allow create roles.

###### deploying
```
$ heroku buildpacks:set https://github.com/heroku/heroku-buildpack-multi.git -a my-catarse-app
$ git push heroku master
$ heroku run rake db:migrate -a my-catarse-app
$ heroku run rake db:seed -a my-catarse-app
```
the first push to heroku will show some warning alert, don't worry ;D

#### done :D
```
$ heroku open -a my-catarse-app
```



