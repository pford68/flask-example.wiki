We may use this for microservices.  It is a Python framework (or micro-framework) geared toward small projects.  Apparently it is used most often for projects with one or two functions.  That describes our microservices perfectly.

## Flask vs. Django
TBD


## Up and running
It actually reminds me of Spring Boot in some ways, but a better analogy would be ExpressJS because of the overall simplicity, and the more functional nature of the routes.

```python
# The Hello World setup automatically by PyCharm (a Python IDE)

from flask import Flask

app = Flask(__name__)


@app.route('/')
def hello_world():
    return 'Hello World!'


if __name__ == '__main__':
    app.run()
```

Adding further routes is much like ExpressJS:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

todos = {
    '1': "Remember the milk",
    '2': 'Get coffee creamer',
    '3': 'Call Professor Foster',
    '4': 'Check out the TPMS warning in the Audi'
}


@app.route('/todos')
def getAll():
    return jsonify(todos)

@app.route('/todos/<id>')
def get(id):
    return todos[id]


@app.route('/')
def hello_world():
    return 'Hello World!'


if __name__ == '__main__':
    app.run()
```

When I navigate to http://localhost:5000/todos, I see this:
```
{
1: "Remember the milk",
2: "Get coffee creamer",
3: "Call Professor Foster",
4: "Check out the TPMS warning in the Audi"
}
```

http://localhost:5000/todos/4, displays this:
```
Check out the TPMS warning in the Audi
```

Pretty simple.



## References
* [Flask project](http://flask.pocoo.org/)
* [Flask RESTful](http://flask-restful.readthedocs.org/en/latest/quickstart.html)
* http://flask-restful.readthedocs.org/en/latest/intermediate-usage.html
* http://tech.pro/tutorial/1213/how-to-build-an-api-with-python-and-flask

### Flask vs. Django
* https://www.airpair.com/python/posts/django-flask-pyramid
* http://www.reddit.com/r/Python/comments/1yr8v5/django_vs_flask/
* https://www.hakkalabs.co/articles/django-and-flask
* http://www.quora.com/Should-I-learn-Flask-or-Django
* https://wakatime.com/blog/25-pirates-use-flask-the-navy-uses-django
