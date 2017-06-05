# Deploying BACKEND

To deploy the monitor system on the machine, do below steps.

1. Clone git repo.

2. Create a Docker image for backend:
```bash
$ docker build -f dockerfile.backend -t sensors-be .
```

3. Create two things:
* envvars.sh - shell script that must look like this:
```bash

```
* directory, where the database file will be stored (as currently the system uses sqlite database)


4. Launch the docker container, mounting the `envvars.sh` script and database directory:
```bash
```

5. As the backend container starts server under gunicorn, it is best to use it along Nginx - so configure it as specified in http://docs.gunicorn.org/en/stable/deploy.html


**NOTE: The backend container starts with `prod_settings` so it won't have `DEBUG=True` which is good. However, it doesn't pass the django deployment checklist specified in [here](https://docs.djangoproject.com/en/1.11/howto/deployment/checklist/). So for a PROPER deployment in REAL environment, please READ THE DOCS.**

# Deploying FRONTEND

The frontend itself can be deployed under any web server - Apache or Nginx, it doesn't matter that much.