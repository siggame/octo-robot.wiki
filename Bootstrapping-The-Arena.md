Bootstrapping The Arena
=======================

Let’s catalog my quest to get the arena running

Phase 1: Gather Ingredients
---------------------------

You will need:

-   an git
-   python2 and the following packages
-   beanstalkc
-   django
-   tastypie

Phase 2: Boostrapping django
----------------------------

Since the manage.py and settings.py are not in tracking, once you clone,
you will need to start a project to create those. Additionally, the code in
the repository expects to be in an app called thunderdome, but cloning
it directly will result in a folder called arena. To get around this I
did the following:

1.  Cloned the arena from redmine
2.  Moved the created ./arena folder to ./thunderdome
3.  Executed `django-admin.py startproject arena`
4.  Moved the ./thunderdome folder inside of the ./arena folder
5.  Made the following changes to my settings.py:
6.  Configured all the normal things (admins, database settings)
7.  Added `thunderdome` to the installed apps. Enabled the admin app.
8.  Set the `ROOT_URLCONF` to be urls
9.  Set the template dirs directive to contain the folder “templates”
    which is at the base of my django project.
10. Next, I created a templates folder at the base of my django project
11. Inside the templates folder I made a symbolic link to the templates
    folder inside the thunderdome folder and called the link
    thunderdome. That is,
    `ln -s ./thunderdome/templates ./templates/thunderdome`
12. I also created a symbolic link in the base templates directory to
    add the base in the thunderdome templates to the base template
    folder. That is `ln -s ./thunderdome/base.html base.html`
13. Edited the root url conf (urls.py)to have the following:

<!-- -->

    from django.conf.urls.defaults import patterns, include, url

    # Uncomment the next two lines to enable the admin:
    from django.contrib import admin
    admin.autodiscover()

    urlpatterns = patterns('',
        # Examples:
        # url(r'^$', 'arena.views.home', name='home'),
        (r'^accounts/login/$', 'django.contrib.auth.views.login',),
        (r'^accounts/logout/$', 'django.contrib.auth.views.logout',),
        url(r'^admin/', include(admin.site.urls)),
        url(r'', include('thunderdome.urls')),

        # Uncomment the admin/doc line below to enable admin documentation:
        # url(r'^admin/doc/', include('django.contrib.admindocs.urls')),

        # Uncomment the next line to enable the admin:
    )

At this point, once I had synced the db, I could login and view the
empty games list.
