Welcome to the sensors-monitor wiki!

## Starting the app
The app is split into FrontEnd (FE) and BackEnd (BE) parts.

### Launching everything through Docker & Docker-compose
Just fire:
```bash
$ docker-compose up
```

And everything will be spawned up and ready to go:
* http://localhost:1337/ - frontend part
* http://localhost:1337/api1/ - 1st monitor/backend/api
* http://localhost:1337/api1/ - 2nd monitor/backend/api

This spawns three containers:
* nginx - which hosts frontend as it is just static files; it does also a reverse proxy to backend1 & backend2
* backend1
* backend2

### Launching just backend part - for development

Install all the dependencies (would be best to do it in a [Python virtual environment](http://python-guide-pt-br.readthedocs.io/en/latest/dev/virtualenvs/), so you won't litter your system's Python) - with pip (Python package manager):
```bash
python3 -m pip install -r requirements.txt
```

Migrate all the applications - this will create the database (currently sqlite, as we don't need anything more complicated for now), create tables and apply schema/data migrations (if there are any):
```bash
python3 ./manage.py migrate
```

Run the development server
```bash
python3 ./manage.py runserver
```
This will host up a development server at http://127.0.0.1:8000/

Working with sensors/django ORM:
* https://i.gyazo.com/65155e7751c7a69f1b89bfa984f6f3b2.png

## Our team

* Piwnik Bartosz - Pifk0 - API tests
* Potoczny Kamil - Kamill0 - frontend
* Szyja Jacek - Neckk - sensors implementation
* Czarnota Dominik - disconnect3d - CTO, sensors data receiver (TCP server), docker images/containers setup & deployment
* Wilczak Anna - CEO, documentation
* Zieliński Dariusz - dareek - frontend
* Szydłowski Krzysztof - krisznal - frontend
* Jar Magdalena - mjar - REST API - backend views & serializers
* Skorwonek Krzysztof - kskowronek - REST API project, backend models, partial implementation of complex measurements
* Tytuła Zofia - manual tests
