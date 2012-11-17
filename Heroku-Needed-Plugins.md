This are the plugins needed to set and configure on Heroku to run Catarse.

[Cron](https://devcenter.heroku.com/articles/cron)- Used to run rake.cron everyday to check not finished projects but marked with can_finish.  

[Sendgrid](https://devcenter.heroku.com/articles/sendgrid) - Used for transactions emails (OLD Version).

[Redis to go] (https://addons.heroku.com/redistogo) - Used for transactions emails. To use this on heroku, one should have at least a worker. After the worker and redis are configured run: bundle exec sidekiq.

[ZerigoDNS](https://devcenter.heroku.com/articles/zerigo_dns) - For domain name handling.
or [Custom Domains configuration](https://devcenter.heroku.com/articles/custom-domains) (not really a plugin) 

[Memcached](https://addons.heroku.com/memcache) - Memcache daemon, necessary to run Catarse on Heroku.







