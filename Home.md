Welcome to the LingoBarter wiki!
================================

Lingobarter是一个语言交换平台。我们提供这样一个平台，让来自不同国家，说着不同语言的用户能够找到满意的语言学习伙伴。

项目目录结构
-----------
```
* .openshift        for openshift cloud service
* etc               fixtures, configurations -- Maybe you will never need to touch it
* lingobarter       Our project main module
  * core                      core module, for the foundation of our framework
    * models                  basic helper model class you may find helpful
    * tests                   core module level test cases
    * app.py                  LingobarterApp class defines in here
    * config.py               LingobarterConfig class defines in here
    * views.py                views classes for home page, or any other public web pages
    * ...                     other folders or files (skipped)
  * ext                       extension module, our project loads all the extensions at startup
  * modules                   The module where our 'business modules' locates, which contains all future business modules.
    * __init__.py             leave it alone. No usage so far.
    * accounts                accounts module for user control: login, logout, signup, user profile management
      * commands              sub-level commands for accounts module, one python script inside stands for one command
        * __init__.py         leave it alone. No usage so far.
        * createsuperuser.py  `createsuperuser` command, way to call it: python lingo.py accounts_createsuperuser
      * tests                 accounts module level test cases
      * __init__.py           leave it alone. No usage so far.
      * main.py               create accounts module here, define routing here.
      * models.py             all the models used by accounts module
      * oauth.py              we don't need care about oauth so far(other business modules don't need oauth.py)
      * views.py              define all the view classes here. We use flask pluggable views instead of annotation.
  * static                    for static assets, css, javascript
  * templates                 templates folder, html pages locates here
  * tests                     lingobarter module level test cases (you will see more 'tests' modules inside other modules)
  * utils                     helper classes, functions, put helpers written by you inside this module for public usage :)
  * __init__.py               lingobarter module starter code, lingo.py will use starter functions locate here.
  * example.local_settings.py this configuration file will never be loaded. You should create your own local_settings.py
  * settings.py               default settings. **Never** change settings here. Create local_settings.py to overwrite.
  * test_settings.py          settings for test mode, used by travis-ci. You don't need to change settings here too.
* requirements      Dependencies frozen list -- used by pip
  * development.txt           Dependencies for development
  * requirements.txt          Dependencies (Core)
  * testing.txt               Dependencies for testing
* Makefile          helper commands for test, run, etc.
* lingo.py          Our project start script -- command based
* wsgi.py           for opensift cloud service, used by apache or nginx
```

