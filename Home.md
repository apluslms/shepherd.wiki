## General points

* No need to support IE 11

## Flask extensions

http://flask.pocoo.org/extensions/

### Common stuff

* [Flask-Classy](https://github.com/apiguy/flask-classy/), tool to help creating class based views
* [Flask-WTF](https://github.com/lepture/flask-wtf), WTForms for flask. Similar to Django Forms.
* [Flask-Gravatar](https://github.com/zzzsochi/Flask-Gravatar/), gravatar images for emails
* [Flask-Cache](https://pythonhosted.org/Flask-Cache/)
* [Celery](http://www.celeryproject.org/) for background tasks (async, websocket)

### Django like flask service

Need to implement generic tool from [simple-payments.helpers.Flask](https://github.com/Aalto-LeTech/simple-payments/blob/master/payments/helpers.py#L44). Example of how that should be used in [simple-payments.__init__](https://github.com/Aalto-LeTech/simple-payments/blob/master/payments/__init__.py)

### Asset management

???

### Authentication and Authorization

[Flask-Login](https://flask-login.readthedocs.io/en/latest/)

* `login_manager.user_loader` -> get user and group objects from cache or DB

[Flask-Principal](https://pythonhosted.org/Flask-Principal/)

* Provides permission concept
* Should support idea of tree style groups ("provides role 'aalto.cs.letech'")

[Flask-Lti-Login](https://github.com/JohnDing1995/flask-lti-login)

* [PyLTI](https://github.com/mitodl/pylti), maybe could be used for LTI related parts
* Flask-Login for user authentication integration
* [Flask-Dance](https://github.com/singingwolfboy/flask-dance), some design ideas could be copied from here. For example, similar to `make_github_blueprint(...)` we could have `make_lti_blueprint`.

User Models

* ~~[Flask-User](https://github.com/lingthio/flask-user/)~~, too integrated with password. Separates first and lastname.
* ~~[Flask-Security](https://flask-security.readthedocs.io/en/3.0.0/)~~, expect the usermodel to include password authentication, which we are not going to have

_Above libs are still probably good sources for examples how to implement Lti-Login in reusable way without database requirements_


### Real time updates to web UI

Server-Side Events vs. WebSockets

* [Flask-SSE](https://github.com/singingwolfboy/flask-sse/) for server-side events

Threads? Maximum concurrent streams?