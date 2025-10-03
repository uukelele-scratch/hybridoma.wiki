## Creating a Todo List app.

In the [Quick Start](https://github.com/uukelele-scratch/hybridoma/wiki/Quick-Start-Guide), you built a simple component. Now, let's build something real: a full-featured, database-backed Todo list application. This walkthrough will introduce you to forms, database integration, and handling lists of data.

### Basic List

First, let's just get a list of items showing up on the page. We'll start with a hard-coded list in our ViewModel.
Let's create the main file: `app.py`.

```python
# app.py

from hybridoma import App, ViewModel, view_model
from pydantic import BaseModel

app = App(__name__)

@app.model
class Todo(BaseModel):
    id: int
    text: str
    done: bool = False

todos = [
    Todo(id=1, text="Learn Hybridoma", done=True),
    Todo(id=2, text="Build a cool app")
]

@view_model(template="todo_list.html")
class TodoList(ViewModel):
    todos: list[Todo] = []
    def __init__(self):
        self.todos = todos

@app.route('/')
async def index():
    return await app.render("index.html")

if __name__ == "__main__":
    app.run(debug=True)
```

`templates/todo_list.html`
```html
<div class="todo-app">
  <h1>My Todos</h1>
  
  <!-- The list of todos -->
  <ul>
    {% for todo in todos %}
      <li>{{ todo.text }}</li>
    {% endfor %}
  </ul>
</div>
```

`templates/index.html`
```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My App</title>
    {{ hy.css() }}
</head>
<body>
    <main>
        {{ hy.component("TodoList") }}
    </main>
</body>
</html>
```

Now, run it. Go to `http://127.0.0.1:5000`. You'll see a bullet list of the todos that we coded earlier.

### Adding New Todos

Now, let's make the app interactive. We'll add a form that allows users to create new todos. This will introduce `hy-submit`.

`app.py`

We need to update our `TodoList` ViewModel. We'll start with an empty list and add a method, `add_todo`, to handle the form submission.

```python

@view_model(template="todo_list.html")
class TodoList(ViewModel):
    todos: list[Todo] = []
    def __init__(self):
        self.todos = []

    def add_todo(self, payload: dict):
        # This method is called by our form's hy-submit.
        # The 'payload' argument is a dictionary containing the form's input values.
        text = payload.get('new_todo_text', '').strip()
        if not text:
            return  # No empty todos allowed

        todo = Todo(text=text, id=len(self.todos) + 1)
        self.todos.append(todo)
```

In `templates/todo_list.html`, we need to add an input to create a new todo.

Add this code above the list of todos:

```html
    <!-- Form to add a new todo -->
    <!-- hy-submit calls the 'add_todo' method on the ViewModel -->
    <form hy-submit="add_todo">
        <fieldset role="group">
            <input type="text" name="new_todo_text" placeholder="What needs to be done?">
            <button type="submit">Add</button>
        </fieldset>
    </form>
```

Now, reload your browser page. You'll be able to add a new todo. It'll appear in the list.

Next, we've got to be able to complete and delete our todos.

### Completing and Deleting todos

We'll need to add two more methods to the TodoList class: `toggle_todo` and `delete_todo`.

```python
@view_model(template="todo_list.html")
class TodoList(ViewModel):
    # ...

    def toggle_todo(self, todo_id: int):
        """Flips the 'done' status of a todo."""
        for todo in self.todos:
            if todo['id'] == todo_id:
                todo['done'] = not todo['done']
                break

    def delete_todo(self, todo_id: int):
        """Deletes a todo."""
        self.todos = [todo for todo in self.todos if todo['id'] != todo_id]
```

`templates/todo_list.html`

Here, we'll update our rendered list to include a click-to-toggle behaviour and a delete button.

```html
    <!-- The list of todos -->
    <ul>
        {% for todo in todos %}
            <li class="{{ 'done' if todo.done else '' }}">
                <!-- Magic: We can simply call `toggle_todo(todo_id)`, and Hybridoma will send this to the class! -->
                <span hy-click="toggle_todo({{ todo.id }})">{{ todo.text }}</span>
                <button class="delete" hy-click="delete_todo({{ todo.id }})">
                    {{ hy.icon("trash-2", 16) }} <!-- Hybridoma comes with lucide icons integration. Find any icon you like at https://lucide.dev/icons/ -->
                </button>
            </li>
        {% endfor %}
    </ul>
```

`templates/index.html`

Add styling for completed todos.

```html
<style>
    <style>
        .done span {
            text-decoration: line-through;
            color: #aaa;
            transition: all 0.3s ease;
        }
    </style>
</style>
```

Restart the app. Now you can add todos, click on their text to toggle a line-through style, and delete them. All of this happens instantly.

Our app is fully functional! But there's one problem: if you restart the server, all your todos disappear. In the final step, we'll connect our app to a real database to make the data persist.

### Database Integration

Now, we can use an actual database. Additionally, we'll edit our class's methods to be asynchronous, for faster database actions.

`app.py`

```python
from hybridoma import App, ViewModel, view_model, db # Import the database.

app = App(__name__, db_path='sqlite:///todos.db') # Define the database path.

class Todo(db.Model): # The Todo class now inherits from db.Model...
    id = db.Column(db.Integer, primary_key=True) # ...and we update its columns to use Flask-SQLAlchemy syntax.
    text = db.Column(db.String(120), nullable=False)
    done = db.Column(db.Boolean, default=False)

@app.before_serving
async def setup_database(): # Create the database if necessary.
    async with app.app_context():
        app.ensure_async(db.create_all)


# The todo-list now uses asynchronous functions, and connects to the database.
@view_model(template="todo_list.html")
class TodoList(ViewModel):
    todos: list[Todo] = []

    @db.transaction
    async def mount(self):
        """Called when the component is first loaded. Fetches initial state."""
        # Gets all the todos from the database.
        self.todos = Todo.query.all()

    @db.transaction
    async def add_todo(self, payload: dict):
        """Adds a new todo to the database and updates the UI."""
        text = payload.get('new_todo_text', '').strip()
        if not text:
            return # No empty todos allowed

        todo = Todo(text=text)
        db.session.add(todo)

        self.todos.append(todo)

    @db.transaction
    async def toggle_todo(self, todo_id: int):
        """Flips the 'done' status of a todo."""
        todo = Todo.query.get(todo_id)
        if todo:
            todo.done = not todo.done

    @db.transaction
    async def delete_todo(self, todo_id: int):
        """Deletes a todo."""
        todo = Todo.query.get(todo_id)
        if todo:
            db.session.delete(todo)
            self.todos = [t for t in self.todos if t.id != todo_id]

# Finally, we can keep the rest.

@app.route('/')
async def index():
    return await app.render("index.html")

if __name__ == "__main__":
    app.run(debug=True)
```

That's it! Now, we just have to restart our app.

Your app now works exactly as before, but with one huge difference: the data is real. Add some todos, mark them as done, then restart the server. Your data is still there.

**Congratulations! You've built a complete, persistent, real-time web application in pure Python.**