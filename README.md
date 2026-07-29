

# Initialize the Flask application
app = Flask(__name__)

# HTML template string containing CSS styling and user interface
HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Python Web App</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f9; color: #333; margin: 0; padding: 40px; display: flex; justify-content: center; }
        .container { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); max-width: 400px; width: 100%; }
        h1 { color: #4A90E2; font-size: 24px; margin-bottom: 20px; }
        input[type="text"] { width: 100%; padding: 10px; margin: 10px 0; border: 1px solid #ccc; border-radius: 4px; box-sizing: border-box; }
        button { background-color: #4A90E2; color: white; padding: 10px 15px; border: none; border-radius: 4px; cursor: pointer; width: 100%; font-size: 16px; }
        button:hover { background-color: #357ABD; }
        .result { margin-top: 20px; padding: 15px; background-color: #eef5fc; border-left: 5px solid #4A90E2; border-radius: 4px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Welcome to Your Python Web App</h1>
        <form method="POST">
            <label for="username">Enter your name:</label>
            <input type="text" id="username" name="username" placeholder="Type here..." required>
            <button type="submit">Submit</button>
        </form>

        {% if name %}
        <div class="result">
            <strong>Hello, {{ name }}!</strong> Your Flask web application is working perfectly without errors.
        </div>
        {% endif %}
    </div>
</body>
</html>
"""

@app.route("/", methods=["GET", "POST"])
def home():
    """Handles the root URL path. Processes form submissions and renders pages."""
    name = None
    if request.method == "POST":
        # Extract and sanitize form data safely
        name = request.form.get("username", "").strip()
    
    return render_template_string(HTML_TEMPLATE, name=name)

if __name__ == "__main__":
    # Start the local development web server
    app.run(debug=True)
    Flask."
