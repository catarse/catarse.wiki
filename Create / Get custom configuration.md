# Catarse Configurations

In catarse we use CatarseSettings to store some configurations

#### Creating / Getting custom configurations

Is very easy to create and get a customs configuration in catarse

First we need to enter into application folder and type:

```
$ bundle exec rails console
```

###### creating a custom configuration
```
$ CatarseSettings[:my_custom_config] = 'Hello'
```

###### getting a custom configuration
```
$ CatarseSettings[:my_custom_config]
#=> 'Hello'
```


#### Troubleshooting

In some cases, when you set or change a configuration takes a while to update the value because of cache

You can solve this justing typing into console 
```
$ Rails.cache.clear
```