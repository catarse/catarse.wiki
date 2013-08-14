This are the plugins needed to set and configure on Heroku to run Catarse.

### Required plugins

[Heroku Postgres](https://devcenter.heroku.com/categories/heroku-postgres)

[Heroku Scheduler Standard](https://devcenter.heroku.com/articles/scheduler)

[New Relic Standard](https://devcenter.heroku.com/articles/newrelic)

[PG Backups Auto - One month retention](https://devcenter.heroku.com/articles/pgbackups)

[Redis to go] (https://addons.heroku.com/redistogo) - Used for transactions emails. To use this on heroku, one should have at least 1 worker.

[ZerigoDNS](https://devcenter.heroku.com/articles/zerigo_dns) - For domain name handling.
or [Custom Domains configuration](https://devcenter.heroku.com/articles/custom-domains) (not really a plugin) 

### Optional plugins

[Papertrail Choklad](https://devcenter.heroku.com/articles/papertrail)

[SSL Endpoint](https://devcenter.heroku.com/articles/ssl-endpoint)