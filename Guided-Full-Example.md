In the [Quick Start](https://github.com/uukelele-scratch/hybridoma/wiki/Quick-Start-Guide), you built a simple component. Now, let's build something real: a full-featured, database-backed Todo list application. This walkthrough will introduce you to forms, database integration, and handling lists of data.

## Basic List

First, let's just get a list of items showing up on the page. We'll start with a hard-coded list in our ViewModel.
Let's create the main file: `app.py`.

```python
# app.py

from hybridoma import App, ViewModel

app = App(__name__)

# We'll use simple dictionaries for now to represent our todos.
todos = [
    {'id': 1, 'text': 'Learn Hybridoma', 'done': True},
    {'id': 2, 'text': 'Build a cool app', 'done': False},
]

@app.view_model(template="todo_list.html")
class TodoList(ViewModel):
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
<article>
  <header>
    <h2>My Todos</h2>
  </header>
  
  <ul>
    {% for todo in todos %}
      <li>{{ todo.text }}</li>
    {% else %}
      <li>You have no todos yet!</li>
    {% endfor %}
  </ul>
</article>
```

`templates/index.html`
```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Todos</title>
    {{ hy.css() }}
</head>
<body>
    <main class="container">
        {{ hy.component("TodoList") }}
    </main>
</body>
</html>
```

Now, run it. Go to `http://127.0.0.1:5000`. You'll see a bullet list of the todos that we coded earlier.

## Adding New Todos

Now, let's make the app interactive. We'll add a form that allows users to create new todos. This will introduce `hy-submit`.

`app.py`

We need to update our `TodoList` ViewModel. We'll start with an empty list and add a method, `add_todo`, to handle the form submission.

```python
@app.view_model(template="todo_list.html")
class TodoList(ViewModel):
    def __init__(self):
        self.todos = []
        # We need a simple way to generate unique IDs for now
        self._next_id = 1

    def add_todo(self, payload: dict):
        """
        This method is called by our form's hy-submit.
        The 'payload' argument is a dictionary containing the form's input values.
        """
        text = payload.get('new_todo_text', '').strip()
        if not text:
            return  # Don't add empty todos

        new_todo = {
            'id': self._next_id,
            'text': text,
            'done': False
        }
        self.todos.append(new_todo)
        self._next_id += 1
```

---

## This Wiki Page is not complete.