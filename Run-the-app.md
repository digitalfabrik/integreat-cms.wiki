Run the following commands:
```
docker stop $(docker ps -a -q)
-docker rm $(docker ps -a -q)
-docker rmi $(docker images -a -q)
-docker volume prune
-docker-compose up
- docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py makemigrations cms"
- docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py sqlmigrate cms 0001"
- docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py migrate"
- docker exec -it $(docker-compose ps -q django) bash -c "python3 manage.py createsuperuser"
```