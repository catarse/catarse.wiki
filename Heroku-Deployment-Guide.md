Deployment of a Catarse app to Heroku follows a similar path to local deployment, with a few major exceptions.

1. Clone the Catarse repository (or fork it and clone your fork)
1. Complete the steps for [local installation](https://github.com/catarse/catarse/wiki/Getting-started) | [(english version)](https://github.com/danielweinmann/catarse/wiki/Getting-Started---english-version).
1. Create a new Heroku instance with the [required plugins](https://github.com/catarse/catarse/wiki/Heroku-Needed-Plugins) installed.
1. Comment out the following lines in `db/migrate/20121226120921_initial_schema.rb`:
        ```SQL
        COMMENT ON EXTENSION pg_trgm IS 'text similarity measurement and index searching based on trigrams';
        ```
        ```SQL
        COMMENT ON EXTENSION unaccent IS 'text search dictionary that removes accents';
        ```
1. Add your heroku subdomain(s) to the following line in `config/routes.rb`
        ```Ruby
          # Channels
          constraints subdomain: /^(?!www|secure|test|local)(\w+)/ do
        ```
1. Set up a Git remote pointing to your instance, and push the code up. It should deploy, probably with errors about missing associations.
1. (optional) Edit `db/seeds.rb` and change any configuration settings you want changed.
1. Run `heroku run rake db:migrate db:seed --app yourapp`
1. If all migrations run, but the output ends with an error, run `heroku run rake db:seed --app yourapp` to ensure the database is seeded.