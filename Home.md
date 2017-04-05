Welcome to the sensors-monitor wiki!

## Starting the app
The app is split into FrontEnd (FE) and BackEnd (BE) parts.

To launch the backend part, you must do these steps:
1. Install all the dependencies (would be best to do it in a [Python virtual environment](http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/), so you won't litter your system's Python) - with pip (Python package manager):
```bash
python3 -m pip install -r requirements.txt
```

2. Migrate all the applications - this will create the database (currently sqlite, as we don't need anything more complicated for now), create tables and apply schema/data migrations (if there are any):
```bash
python3 ./manage.py migrate
```

3. Run the development server
```bash
python3 ./manage.py runserver
```
This will host up a development server at http://127.0.0.1:8000/
