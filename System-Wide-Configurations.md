## Heroku Needed Plugins
[[Heroku Needed Plugins]]

## Login applications
Facebook, Gmail, Orkut, Twitter, Yahoo, LinkedIn, GitHub

To configure the login application we need to go to the console (rails -c), and issue the command (Twitter example):

```
OauthProvider.create :name => 'Twitter', :key => 'myconsumerkey', :secret => 'myconsumersecret', :strategy => 'Twitter', :path => 'twitter'
```

## Payment Gateways
[PayPal](https://www.paypal.com/) 

To configure paypal we need to go to the console (rails -c), and issue the command:

```
CatarseSettings[:paypal_username] = "paypal username"

CatarseSettings[:paypal_password] = "paypal password"

CatarseSettings[:paypal_signature] = "paypal signature"
```

[MoIp](http://site.moip.com.br/)  (only in Brazil)

To configure moip we need to go to the console (rails -c), and issue the command:

```
CatarseSettings[:moip_token] = "MoIP Token"
```

## File/image storage

[Amazon S3](http://aws.amazon.com/s3/)

To configure Amazon S3 we need to go to the console (rails -c), and issue the command:

```
CatarseSettings[:aws_access_key] = "S3 access key"

CatarseSettings[:aws_secret_key] = "S3 secret key"

CatarseSettings[:aws_bucket] = "S3 bucket name"
```

[SendGrid](http://sendgrid.com/) - Transactional emails

To configure SendGrid need to go to the console (rails -c), and issue the command:

```
CatarseSettings[:sendgrid] = "sendgrid key"
```

Then open the file "catarse/app/config/initializers/sendgrid.rb", and change the user_name.

## Analytics

[Google Analytics](http://www.google.com/analytics/) - Site visits analysis

To configure Google Analytics open the file "catarse/app/views/layouts/_analytics.html.slim", and
change _setAccount value.

## Other external integrations
[Gravatar](http://en.gravatar.com/) - Globally Recognized Avatar
(nothing to Do!?)