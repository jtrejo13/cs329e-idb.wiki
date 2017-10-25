# Front-End
## HTML
HTML (Hyper Text Markup Language) is the basic building block of web pages. HTML elements are used to determine the structure of HTML pages. Tags such as `<h1></h1>` (a level 1 heading) specify the type of element. A typical HTML page includes a header (`<head></head>`) and a body (`<body></body>`). The header includes meta data such as a title to appear on the browser tab. The body contains the actual content to appear on the page. HTML pages are enclosed bythe `<html></html>` tags.
## CSS
CSS (Cascading Style Sheets) is a language used to style HTML pages by defining how elements should be displayed. CSS files that are externally stored can be used to style multiple HTML pages, making consistent styling of an entire website much simpler. When using CSS internally, it goes in the header of the HTML file, but external files are preferred. A simple template for CSS is `selector {property:value; property:value;}`. The property:value comprises a style declaration for that selector; for example, paragraphs could be styled red with the code `p {color:red;}`. Elements can be selected by element type, id, or by class. Note that element tags do not include `<>` when used as selectors. Id tags are preceded by '#' and class tags are preceded by `.`.
## JavaScript
JavaScript is used to determine the behavior of web pages. It can be used to program how the web page should respond to user input. In HTML, JavaScript is enclosed by `<script></script>` tags. JS can be included anywhere in the document; however, since it can take longer for this code to compile, it is recommended that it be put at the bottom of the body so that the rest of the HTML page renders.
## Bootstrap
Bootstrap is a framework for HTML, CSS, and JavaScript. This framework is free and makes the process of web development easier by providing templates. Bootstrap also can be used to make web pages responsive to screen size so that they look good on any screen, from phone to large monitor. Instead of having to download Bootstrap, it can be accessed from the CDN (Content Delivery Network). Important aspects of Bootstrap include containers, which can be specified as fluid to fit the full width of the screen, and columns. Bootstrap divides the width of the viewport into 12 columns; different divisions can be specified to take up a certain number of these columns depending on the screen size. 

# Back-End
## Python3.5
Python is a high-level object-oriented programming language. It is used in a wide variety of fields because it is syntactically simpler than some other programming languages like C++ or Java.

Using the python interpreter in the console, you can access "The Zen of Python" with the command `import this`. This describes some of the philosophy of Python:

"The Zen of Python, by Tim Peters 

Beautiful is better than ugly. 
Explicit is better than implicit. 
Simple is better than complex. 
Complex is better than complicated. 
Flat is better than nested. 
Sparse is better than dense. 
Readability counts. 
Special cases aren't special enough to break the rules. 
Although practicality beats purity. 
Errors should never pass silently. 
Unless explicitly silenced. 
In the face of ambiguity, refuse the temptation to guess. 
There should be one-- and preferably only one --obvious way to do it. 
Although that way may not be obvious at first unless you're Dutch. 
Now is better than never. 
Although never is often better than *right* now. 
If the implementation is hard to explain, it's a bad idea. 
If the implementation is easy to explain, it may be a good idea. 
Namespaces are one honking great idea -- let's do more of those!"
## Flask0.12.2
Flask is a Python microframework. It can be used for routing web pages, and it works with Jinja templates to render HTML from separate files. Set up can be as simple as this: 

`$ pip install Flask`

`$ FLASK_APP=hello.py flask run`

`* Running on http://localhost:5000/`

In order to use Flask objects, the Flask class must be imported from flask.
`from flask import Flask`
A flask object can then be created as such:
`app = Flask(__name__)`

In order to route specific URLs using flask, @app.route is used:
`@app.route('/')`
A function for that URL can then be defined, including a return:

`def hello_world():`

`    return 'Hello, World!'`

Instead of returning HTML directly in this function, flask can render an HTML template.

The standard flask directory includes a templates folder and a static folder. When rendering a template, flask automatically looks in the template folder. The static folder can be used for image, CSS, and json files.
## Jinja2.9.6
Jinja2 (http://jinja.pocoo.org/docs/2.9/) is a language to build HTML templates for Python.  First, a base template is created which acts as a skeleton containing blocks. Child templates can overwrite these blocks; anything not specified by the child template will remain the same as the base template.  Flask is used to render each child template when its url is accessed, which extends the base template and builds the HTML file on command.

# Embedding-Media Services
Right now, the only embedded media we include on the website are YouTube videos. YouTube actually provides the code to embed videos when you click "share" on a video and then "embed." The code is simple:

`<iframe width="560" height="315" src="https://www.youtube.com/embed/hT_nvWreIhg" frameborder="0" allowfullscreen></iframe>`

For now, that's all we have for embedded media.