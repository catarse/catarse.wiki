This page documents the steps to get Catarse up and going in English. Maybe there should be a separate branch for this?

Update config/initializers/locale.rb to say: 

I18n.default_locale = :en

You will want to re-start your Rails server and clear your browser cookies after making this change.

There are several files that contain Portugese text. These will need to be translated by hand. They include:

1. app/views/projects/backers/\_anonymous\_warning.pt.html.slim
1. app/views/projects/backers/\_back-text.pt.html.slim
1. app/views/projects/\_formatting\_tips.pt.html.haml
1. app/views/static/\_guidelines\_text.pt.html.haml
1. app/views/static/\_how_it_works.pt.html.haml
1. app/views/static/\_more\_tips.pt.html.haml
1. app/views/static/faq.pt.html.haml
1. app/views/static/privacy.pt.html.haml
1. app/views/static/terms.pt.html.haml

We are planning to use some kind of CMS manager to handle text like **faq**, **privacy** and **terms** (probably others), that will change for almost all sites using this app. Probably the best option is something that we can integrate to catarse code and can handle different translations

