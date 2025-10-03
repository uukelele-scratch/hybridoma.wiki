## API Reference

This page provides a detailed reference for the core components of the Hybridoma framework.

### `App` Object

The `App` object is the heart of your Hybridoma application. It's a subclass of `quart.Quart` and inherits all of its functionality, with some Hybridoma-specific additions.

#### Initialization

You create an instance of the `App` like you would with Flask or Quart.

```python
from hybridoma import App

app = App(__name__)
```

**Parameters:**

*   `import_name`: Same as in Flask/Quart, usually `__name__`.
*   `db_path` (optional): A string containing the SQLAlchemy database connection URI. If provided, this will automatically initialize the built-in `db` object.
*   `**kwargs`: Any other keyword arguments are passed directly to the `quart.Quart` constructor.

#### Decorators

##### ~~`@app.view_model(template)`~~ (deprecated)

Registers a class as a ViewModel and links it to a component template.

**Deprecated** - Replaced by `from hybridoma import view_model`

*   `template`: The path to the Jinja2 template file for this component, relative to your `templates` folder.

```python
@app.view_model(template="my_component.html")
class MyComponent(ViewModel):
    # ...
```

##### `@app.model`

A decorator to mark a class as a database model. It's used to integrate with the built-in `db` object. The decorated class should inherit from `db.Model`.

```python
from hybridoma import db

@app.model
class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True, nullable=False)
```

#### Methods

##### `app.run()`

Starts the development server.

*   Accepts the same arguments as `quart.Quart.run()` (e.g., `host`, `port`, `debug`).

```python
if __name__ == "__main__":
    app.run(debug=True)
```

##### `await app.render(template_name, **context)`

Renders a top-level page template. Similar to Flask/Quart's `render_template` method.

```python
@app.route('/')
async def index():
    return await app.render("index.html")
```

### `ViewModel` Class

A `ViewModel` is a Python class that acts as the brain for a live component. It holds the component's state and the methods that can be called from the frontend.

Your ViewModels should inherit from `hybridoma.ViewModel`.

#### State

Any instance attribute (e.g., `self.my_variable`) is considered part of the component's state and is automatically made available to the Jinja2 template.

**Rule of Thumb:** All state variables should be initialized in the `__init__` method to ensure each component instance gets its own unique state.

```python
from hybridoma import ViewModel

class Counter(ViewModel):
    def __init__(self):
        # This is state. The template can access `{{ count }}`.
        self.count = 0
```

#### Lifecycle Methods

##### `__init__(self)`

The standard Python constructor. Use this to set the initial values for your component's state.

##### `mount(self)` (or `async def mount(self)`)

An optional method that is called **once** when a component is first created. This is the ideal place to load initial data from a database or an external API.

If your `mount` method performs I/O, it should be defined as `async` and use the appropriate `await` calls.

```python
class TodoList(ViewModel):
    def __init__(self):
        self.todos = []

    # 'mount' is synchronous here because our @db.transaction makes it so.
    @db.transaction
    def mount(self):
        self.todos = Todo.query.all()
```

#### Action Methods

Any other method you define on the ViewModel can be called from the frontend using `hy-click` or `hy-submit`.

*   **Arguments:** Methods can accept arguments (numbers, strings, booleans) passed from the frontend.
*   **Form Submissions:** If a method is called by `hy-submit`, its first argument will be a dictionary containing the form's data.
*   **Asynchronicity:** Action methods can be `def` (synchronous) or `async def` (asynchronous).

```python
class MyComponent(ViewModel):
    # Called with hy-click="delete_item(5)"
    def delete_item(self, item_id: int):
        ...
    
    # Called with hy-submit="create_item"
    def create_item(self, payload: dict):
        name = payload.get('item_name')
        ...
```

### `hy` Template Helpers

Hybridoma injects a helper object named `hy` into all your Jinja2 templates.

#### `{{ hy.component("ViewModelName") }}`

Renders and injects a live component into your page.

*   `"ViewModelName"`: A string with the **exact class name** of the ViewModel you want to render.

```html
<main>
    {{ hy.component("TodoList") }}
    {{ hy.component("ChatWindow") }}
</main>
```

#### `{{ hy.css() }}`

Renders the `<link>` tag for the built-in, zero-config Pico.css stylesheet for instant, beautiful styling. This is optional.

```html
<head>
    {{ hy.css() }}
</head>
```

#### `{{ hy.icon("icon-name") }}`

A convenience helper to render an icon from the [Lucide](https://lucide.dev/) icon set.

*   `"icon-name"`: The name of the icon (e.g., `"send"`, `"trash-2"`).
*   `height` (optional): The height of the icon in pixels. Defaults to `24`.
*   `width` (optional): The width of the icon in pixels. Defaults to the same as `height`.

```html
<button type="submit">
    {{ hy.icon("send", 16) }}
    Send
</button>
```

### `db` Object

Hybridoma provides a pre-configured `db` object for database integration, built on top of `Flask-SQLAlchemy`. It provides a familiar API for Flask developers while ensuring async safety.

#### Initialization

The `db` object is automatically initialized if you provide the `db_path` argument to the `App` constructor.

```python
from hybridoma import App, db

app = App(__name__, db_path='sqlite:///app.db')

class User(db.Model):
    # ...
```

#### `@db.transaction`

A decorator for your ViewModel methods that handles database session management (commits and rollbacks) automatically. **Any method that interacts with the database should use this decorator.**

*   The decorated method can be `def` or `async def`.
*   It automatically wraps your synchronous database calls (`Todo.query.all()`, `db.session.add()`) in a way that is safe for an `async` environment.

```python
@db.transaction
def delete_todo(self, todo_id: int):
    todo = Todo.query.get(todo_id)
    if todo:
        db.session.delete(todo)
    # No db.session.commit() needed!
```

### Frontend Directives

These are special HTML attributes that bridge your frontend to your Python backend.

#### `hy-click`

Triggers a ViewModel method when an element is clicked.

*   **Value:** A string with the name of the method to call.
*   **Arguments:** You can pass arguments directly. They will be parsed as JSON.

```html
<button hy-click="increment()">+</button>
<button hy-click="delete_item({{ item.id }})">{{ hy.icon("trash") }}</button>
<button hy-click="set_filter('active')">Show Active</button>```

#### `hy-submit`

Triggers a ViewModel method when a form is submitted.

*   **Value:** A string with the name of the method to call.
*   **Payload:** The form's data is automatically collected and passed as a single dictionary `payload` to your Python method. The keys of the dictionary are the `name` attributes of your form's inputs.

```html
<form hy-submit="create_user">
    <input type="text" name="username">
    <input type="password" name="password">
    <button type="submit">Create</button>
</form>
```

#### `hy-init`

Executes a JavaScript expression when an element is first loaded onto the page. This is the "escape hatch" for integrating with third-party JavaScript libraries.

*   **Value:** A string of JavaScript code.
*   **Context:** Inside the expression, the `this` keyword refers to the element itself.

```html
<!-- Example: Using a JS charting library -->
<canvas hy-init="new Chart(this, { ... chart config ... })"></canvas>

<!-- Example: Focusing an input on page load -->
<input type="text" hy-init="this.focus()">
```