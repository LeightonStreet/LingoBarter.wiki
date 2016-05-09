Welcome to the LingoBarter wiki!
================================

Lingobarter是一个语言交换平台。我们提供这样一个平台，让来自不同国家，说着不同语言的用户能够找到满意的语言学习伙伴。

文档目录
-------
* [Git Help](https://github.com/LeightonStreet/LingoBarter/wiki/Git-Help)
* [development setup](https://github.com/LeightonStreet/LingoBarter/wiki/development-setup)
* [Database Design](https://github.com/LeightonStreet/LingoBarter/wiki/Database-Design)
* [`common` module](https://github.com/LeightonStreet/LingoBarter/wiki/common-module)
* [`accounts` module](https://github.com/LeightonStreet/LingoBarter/wiki/accounts-module)
* [`search` module](https://github.com/LeightonStreet/LingoBarter/wiki/search-module)
* [`barter` module](https://github.com/LeightonStreet/LingoBarter/wiki/barter-module)
* other modules documents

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

项目模块
--------

目前，`accounts`模块已经基本建好，`accounts`模块主要负责用户控制，包括全局的访问权限控制，用户注册，用户的登入登出，用户信息管理等等。除此之外我们还有`search`模块，`barter`模块，`moments`模块，以及未来的`study`子系统。

### accounts模块

全权负责用户控制。具体功能如下：
* 用户登入和登出
* 用户注册，用户找回密码
* 用户信息与设置管理
* oauth第三方登入
* 全局权限控制（验证用户是否已登录，验证用户是否有权限访问相应的url，触发相应的websocket事件）

### search模块

全权负责用户间的互相发现。具体功能如下：
* 对口用户推荐（智能推荐，多种权重因子考虑）
* 定向用户查询（包括多种filter，以及高级查询）

### barter模块

全权负责用户间的沟通。具体功能如下：
* 语言学习伙伴，以及陌生人的管理（发送添加伙伴请求，添加伙伴，删除伙伴，拉黑任何人，举报任何人，以及conversation的设置）
* 群组聊天的管理（拉人，删人，以及conversation的设置）
* 消息列表管理（最近都与谁聊天了）
* **聊天功能本身**（发送消息，撤回消息。消息包括：表情，文字，语音，图片，等等）
* 附加组件（翻译，加辅助信息：拼音，音标，平假片假名，改错，收藏：收藏功能可为后续的学习平台提供信息支持）

### moments模块

全权负责用户间的社交。具体功能如下：
* 发帖
* 赞
* 回复

> 关于moments模块，我还没有想法是搞一个开放的moments，还是仅限于学习伙伴间的moments，moments的作用不能像微信那样单一，今后可以用来share一些语言学习心得，语言表达用法，以及自己收藏整理的试卷（需要学习平台的开发）

### study模块

Skip.

项目分工
-------

### 服务器端

负责人：杨昕，徐浩翔，李赫

The server-side program is written in Python(Flask, MongoDB). Websocket is currently adopted for the implementation of our instant messaging system. The Documents needed to read are:
* Database related:
  * [Introduction to MongoDB](https://docs.mongodb.org/manual/introduction/) (The whole introduction section, including the four sub-sections)
  * [MongoDB CRUD Introduction](https://docs.mongodb.org/manual/core/crud-introduction/) (If you want to know more, read the following three sections)
  * [MongoDB Data Modeling Introduction](https://docs.mongodb.org/manual/core/data-modeling-introduction/) (Only this section is enough)
  * [Flask-MongoEngine Quickstart](http://docs.mongoengine.org/projects/flask-mongoengine/en/latest/)
  * [MongoEngine Complete Documentation](https://mongoengine-odm.readthedocs.org/en/latest/index.html)
* Server related:
  * [Flask Quickstart](http://flask.pocoo.org/docs/0.10/quickstart/)
  * [Flask Pluggable Views](http://flask.pocoo.org/docs/0.10/views/)
  * [Flask Applicaiton Context](http://flask.pocoo.org/docs/0.10/appcontext/)
  * [Flask Request Context](http://flask.pocoo.org/docs/0.10/reqcontext/)
  * [Flask Restful Webservice](http://flask-restful.readthedocs.org/en/latest/quickstart.html#resourceful-routing)
* Websocket related:
  * [Flask Socketio](https://flask-socketio.readthedocs.org/en/latest/)
* Other used extensions (You may never need to read these):
  * [Flask Security](https://pythonhosted.org/Flask-Security/)
  * [Flask WTForms](http://flask.pocoo.org/docs/0.10/patterns/wtforms/)
  * [Flask Admin](https://flask-admin.readthedocs.org/en/latest/)
  * [Flask Flask-Gravatar](https://pythonhosted.org/Flask-Gravatar/)
  * [Flask Mail](https://pythonhosted.org/Flask-Mail/)
  * [Celery](http://docs.celeryproject.org/en/latest/index.html)

### web前端

负责人：李赫，罗方冰

The Client-side program may use the following libraries:
* CSS template framework
  * [Semantic](http://semantic-ui.com/)
* JavaScript Utility frameworks:
  * [jQuery](http://api.jquery.com/)
  * [AngularJS](https://angularjs.org/)
* Template Engine: Jinja
  * [Template Setup in Flask](http://flask.pocoo.org/docs/0.10/templating/)
  * [Template Designer Documentation](http://jinja.pocoo.org/docs/dev/templates/)
* Websocket-related:
  * [socket.io](http://socket.io/docs/) (only need to read client API)

### 移动端（Android）

负责人：王琪，徐浩翔

* Recommend to use [Android Studio](http://developer.android.com/sdk/index.html)
* Use [Lynda](http://www.lynda.com/nmhpexp4) to learn Android.