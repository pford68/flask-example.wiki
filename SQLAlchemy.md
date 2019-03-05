SQLAlchemy is a Python database ORM toolkit.  You can use it with Flask (specifically with the `flask_alchemy` module) to interact with SQL databases.  It's like Hibernate for Python.

## Up and running
### Example<sup>[1](#init_app)</sup>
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

## Model classes
Usually you should not have to add a constructor (`__init__`) to your model classes because SQLAlchemy adds an implicit constructor to all model classes which accepts keyword arguments for all its columns and relationships. If you decide to override the constructor for any reason, make sure to keep accepting `**kwargs` and call the super constructor with those `**kwargs` to preserve this behavior:

```python
class Foo(db.Model):
    # ...
    def __init__(**kwargs):
        super(Foo, self).__init__(**kwargs)
        # do custom stuff
```

## Notes
1. <a name="init_app"></a>Note the problem in this example.  We have to create the Flask app and pass it to the SQLAlchemy factory.  That creates the potential for circular dependencies if move the Model classes to separate files (as we should):  the application needs to import the Models (at least indirectly, yet the models need the SqlAlchemy object, and need the application in order to initialize it.  The solution is three-fold:
   1. Call the `SQLAlchemy()` factory in `__init__.py` and import the resulting SQLAlchemy instance in other files.
   1. Call `SQLAlchemy()` without arguments in step 1 above.
   1. Later, after creating the Flask application object, pass it to the SQLAlchemy object, imported from `__init__.py`, with `init_app()`.

   ```python
    # example/application.py
    from flask import Flask, jsonify
    from example import conn
    from example.todo import Todo
    from example.configuration import get_config
    import example.profile


    app = Flask(__name__)
    app.config.from_object(get_config())      # Configuring the app based on the Configuration class
    app.app_context().push()                  # Necessary for the next line to add the app to the SQLAlchemy object.
    conn.init_app(app)                        # Initializing the global SQLAlchemy object after the app has been created.
    profile = example.profile.init()          # Assign the profile to a reference to avoid garbage collection.
    ```

    ```python
    # example/__init__.py
    from flask_sqlalchemy import SQLAlchemy

    conn = SQLAlchemy()
    ```

    * See the comments under [this StackOverflow answer](https://stackoverflow.com/q/51955457).
     >I will suggest you to move db = SQLAlchemy() object instantiation to __init__.py in root module where you declare your models. Then try to import it in app, next do db.init_app(app) in init.py. Finally import db from __init__.py to your models.py – needtobe Aug 21 '18 at 20:53 


## References
* http://flask-sqlalchemy.pocoo.org/2.3/quickstart/
* https://www.sqlalchemy.org/

### JSON
* https://www.reddit.com/r/Python/comments/2vie3p/is_this_the_right_way_to_convert_sqlalchemy/