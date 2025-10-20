Hybridoma makes it incredibly easy to call Python functions from client-side JavaScript, replacing the need for a REST API.

You can even add this to your existing app.

This is great, because it:
* **adds obfuscation layers between the frontend and backend** (preventing bots from exploiting a visible API)
* **enhances speed** (as it leverages an existing websocket connection rather then sending an API request each time)
* **provides an extreme simplification of syntax** (in comparison with creating a HTTP request in JS each time)

First, let's create the simple app.

```python
from hybridoma import App, expose

app = App(__name__)

@expose
def add(a, b): # Supports async functions as well
    return a + b # You can also raise Python errors and they will be treated as JavaScript errors.

@app.route("/")
async def index():
    return app.render("index.html")

if __name__ == "__main__":
    app.run(debug=True)
```

Now, let's create the `templates/index.html` file:

```html
<p>Open the browser console to view the result.</p>
<script>
const num1 = 5;
const num2 = 7;

portal.add(num1, num2)
    .then(result => {
        console.log("Result:", result);
    })
    .catch(error => {
        console.log("An error occured:", error);
    })
</script>
```

Alternatively, you could use async.

```html
<p>Open the browser console to view the result.</p>
<script>
async function main() {
    const num1 = 5;
    const num2 = 7;

    try {
        const result = await portal.add(num1, num2);
        console.log("Result:", result);
    } catch (error) {
        console.log("An error occured:", error);
    }
}

main();
</script>
```

Finally, run the script and open `localhost:5000` in your browser.

You'll be able to see the result of the addition function.

You can try more in your browser console by typing things like:

```javascript
await portal.add(6, 7);
await portal.add(8, 9);
```

And, you can also expose more functions in the backend. For example:

```python
@expose
def unpack(arg1: dict):
    return [v for v in arg1.values()]
```

```javascript
const item1 = "Python";
const item2 = "JavaScript";
const item3 = "Hybridoma";
await portal.unpack({ item1, item2, item3 });
```

Hybridoma can map JavaScript objects to Python dictionaries, arrays to lists, strings, integers, and more.