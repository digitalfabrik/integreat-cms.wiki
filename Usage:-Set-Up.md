# Local development setup

## Clean up your docker environment
```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
docker rmi $(docker images -a -q)
docker volume prune
```

## Internationalization (i18n)
To make use of the translated backend, compile the django.po file as follows:
```
django-admin compilemessages
```
If you use a virtual python environment, be sure to use the ´--exclude´ parameter or execute this command in the backend or cms directory, otherwise all the translation files in your venv will be compiled, too.


## Start the local development server
```
docker-compose up
```

## Update your database structure
Open a new terminal while the server is running
Change ´0001´ to the number of the migration created by `makemigrations`
```
docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py makemigrations cms"
docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py sqlmigrate cms 0001"
docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py migrate"
```

## Create an account for the backend
Open a new terminal while the server is running
```
docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py createsuperuser"
```

## Usage
Log into the CMS backend at http://localhost:8000

## Miscellaneous
* keep in mind that we are using Python 3.x, so use `python3` and `pip3` on your bash commands
* get a bash shell in the django container: `docker exec -it $(docker-compose ps -q django) bash`
* enter postgres container: `docker exec -it $(docker-compose ps -q postgres) psql -U"integreat" -d "integreat"`
