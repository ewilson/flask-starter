### Flask-Starter

This is just a simple working example of a Flask web application. 
The idea is that you can first verify that 
it works on your machine, then use it as a starting point for your application.

#### Installation

First, clone this repository into the directory of your choice:

    $ cd my/python/projects
    $ git clone git@github.com:ewilson/flask-starter.git

Next, create a Python virtual environment. A virtual environment keeps the packages required by this project separate from other Python projects on your machine.

Using Python 3.14:

    py -3.14 -m venv venv

Activate the virtual environment.

##### Windows (PowerShell):

    .\venv\Scripts\Activate.ps1

##### Linux / macOS:

    source venv/bin/activate

You should now see (venv) at the beginning of your command prompt, indicating that the virtual environment is active.

Install the required packages:

    python -m pip install --upgrade pip
    pip install -r requirements.txt

The requirements.txt file identifies the Python packages required by this application.

You only need to create the virtual environment once. Each time you return to the project, activate the existing environment before working.

To leave the virtual environment when finished:

    deactivate

#### Running the application

    $ python app.py

Now navigate to [localhost:5000](http://localhost:5000/) to verify that it is running locally. 
On that page there will be links to the other examples.

Examine `app.py` and the templates and see if you can understand what is going on.

#### Templates

Notice that the `hello.html`, `bye.html`, and `form.html` templates extend the `base.html` template, when establishes the `title`
and links to `style.css`. Also notice that Flask expects you to use a `templates` folder.

#### Debug mode

You may notice `debug=True` in `app.py`. You shouldn't have this in production, but it is extremely useful
in development. In particular, it allows for automatic reloading of your application on each save.
