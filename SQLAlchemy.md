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

#### To create the initial database
Import the "db" object above and run the `SQLAlchemy.create_all()` method to create the tables and database:
```python
from yourapplication import db
...
db.create_all()
```

#### Inserting data
```python
from yourapplication import User

# Creating users
admin = User(username='admin', email='admin@example.com')
guest = User(username='guest', email='guest@example.com')

# Commit the User objects aobe to the database to perform the insert.
db.session.add(admin)
db.session.add(guest)
db.session.commit()
```
1. Create the model objects to insert.
1. Add them to the session with `db.session.add()`.
1. Commit them with `db.session.commit()`.


#### Retrieving data
```python
User.query.all()                                #Returns [<User u'admin'>, <User u'guest'>]
User.query.filter_by(username='admin').first()  #Returns <User u'admin'>
```

#### Model classes
Usually you should not have to add a constructor (`__init__`) to your model classes because SQLAlchemy adds an implicit constructor to all model classes which accepts keyword arguments for all its columns and relationships. If you decide to override the constructor for any reason, make sure to keep accepting `**kwargs` and call the super constructor with those `**kwargs` to preserve this behavior:

```python
class Foo(db.Model):
    # ...
    def __init__(**kwargs):
        super(Foo, self).__init__(**kwargs)
        # do custom stuff
```


## References
* http://flask-sqlalchemy.pocoo.org/2.3/quickstart/
* https://www.sqlalchemy.org/

### JSON
* https://www.reddit.com/r/Python/comments/2vie3p/is_this_the_right_way_to_convert_sqlalchemy/