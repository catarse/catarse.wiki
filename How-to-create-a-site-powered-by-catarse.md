To create a website _powered by Catarse_ you have to follow a few steps:

* Fork our repository.

* Define a _path_ for your site that is different from all the sites we already have. You can check the sites we have at /app/stylesheets/sites/*.sass. These are the paths that are already taken.

* Create a SASS file for your site at /app/stylesheets/sites/your_path.sass and customize it with your own CSS. The site specific CSS will be loaded after the main site's CSS, so be sure to override everything from the main site that you don't want in your site.

* Create the locale files for your site at /config/locales/sites/your_path.[locale].yml, where [locale] means the locale you're using. If you want your site to be internationalized, you should copy all the locales existent on the other sites.

* Create a folder for your site at /app/views/sites/your_path and create all the partials needed for it. We suggest that you take a look at the existent sites, copy the files, and then change them.

* Create a folder for your site at /public/images/sites/your_path and create all the images needed. We suggest that you take a look at the existent sites and copy the files and then overwrite them.

* If you want to store any additional static files, create a folder on /public/sites/your_path and use it for this end.

* Push your changes to your repository and then send us a pull request.

It would be nice to have some Rails Generators doing the job of creating the file structure for us. If you want to help, maybe you can do this :)