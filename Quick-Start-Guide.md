## Quick Start Guide

Build your first Hybridoma counter app in 2 minutes.

### Installation
```
$ pip install hybridoma -U
```

### Setup
Create a folder for the project.
```
$ mkdir hybridoma-counter && cd hybridoma-counter
```

### Code
First, we need to create the main application code.
This will go in `app.py`.

```python
# app.py

from hybridoma import App, ViewModel

# initialize the app
app = App(__name__) # just like Flask :)

# create the ViewModel
@app.view_model(template="counter.html")
class Counter(ViewModel):
    def __init__(self):
        self.count = 0
    
    def increment(self):
        self.count += 1

    def decrement(self):
        self.count -= 1

# create the route to serve the index
@app.route('/')
async def index():
    return await app.render("index.html")

# run the app!
if __name__ == "__main__":
    app.run(debug=True)
```

Now, we need to make the View. It's simple HTML and Jinja2.

Create a folder named `templates` and put this file (`counter.html`) inside.

```html
<article>
    <h1>Count: {{ count }}</h1> <!-- The `self.count` variable we created in the ViewModel. -->
    <!-- Don't worry about live updates - hybridoma manages them for you :) -->
    <div role="group">
        <button hy-click="decrement()">-</button>
        <button hy-click="increment()">+</button>
        <!-- These call the methods we defined in the ViewModel. -->
    </div>
</article>
```

Finally, we just need to create the main page.

This will live in `templates/index.html`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Counter App</title>
    <!-- Simple CSS -->
    {{ hy.css() }}
</head>
<body>
    <main class="container">
        <!-- Our Counter app. -->
        {{ hy.component("Counter") }}
    </main>
</body>
</html>
```

Now, your file structure should look like this:

```
.
├── app.py
└── templates/
    ├── counter.html
    └── index.html
```

### Run the app

We're done. Already.

Let's run our app!

```
$ python app.py
```

Open `http://127.0.0.1:5000` in your browser. Click the buttons.

Watch the number change instantly. No page reloads. No custom JS.

Now try open it from another tab. Put them in split screen. Try on another device. Maybe even from another network. Everything updates, in real time.

You just built a reactive web component in pure Python. That's the power of Hybridoma. Now imagine what you can build next.

Ready for a real app? Head to the [Full Example](https://github.com/uukelele-scratch/hybridoma/wiki/Guided-Full-Example).