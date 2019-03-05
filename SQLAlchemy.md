SQLAlchemy is a Python database ORM toolkit.  You can use it with Flask (specifically with the `flask_alchemy` module) to interact with SQL databases.

## Up and running
### Example
```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy

app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:////tmp/test.db'
db = SQLAlchemy(app)


class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)

    def __repr__(self):
        return '<User %r>' % self.username
```

## References
* http://flask-sqlalchemy.pocoo.org/2.3/quickstart/
* https://www.sqlalchemy.org/

### JSON
* https://www.reddit.com/r/Python/comments/2vie3p/is_this_the_right_way_to_convert_sqlalchemy/