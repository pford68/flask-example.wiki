## First Impressions
It actually reminds me of Spring Boot in some ways, but a better analogy would be ExpressJS because of the simplicity of the routing, and the more functional nature of the routes.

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