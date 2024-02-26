FROM node:20

WORKDIR /myapptest

COPY . .

RUN npm install

EXPOSE 3000

CMD ["npm", "start"]

-----------------------------

docker build .

docker image ls

docker run 74565a8b67d2

docker run -p 3000:3000 74565a8b67d2

docker run -d -p 3000:3000 74565a8b67d2        --- > detach mode

docker run -d -p 3001:3000 74565a8b67d2        ---> different  container

docker ps                 ---> see the running container 

docker ps -a                ------------> to see all containers

docker stop oving_kepler    ----> stop the running conatiners 

docker rm loving_kepler    -----> remove conatiner

docker run -d --rm -p 3000:3000 74565a8b67d2     -------> remove container once its stopped 

docker run -d --rm --name "myapp" -p 3000:3000 74565a8b67d2         -----> assign name to docker conatiner


docker build -t myapp:02 .    ----> image taging with version -- in this case version is 02, everytime we change the version. It will create new image

docker rmi myapp:02      ---- > deleting the image we use "rmi"  i stand for image

docker build -t nitinpatil03/dokublearn .  --- > check docker image with repository name 

docker push nitinpatil03/dokublearn  ----> once the image is created push the image to docker repository with docker command. 

docker tag myapp:02 nitinpatil03/dokublearn:02  ----> Change the tag of images 

docker run -it imagename  -----> for interactive terminal 

docker run -it --rm -v myvolume:/myapp/ imagename

docker run -v /localsytem file path/server.text:/myapp/server.text imagename   -------> binds system file to container file. 

.dockerignore    ----> whatever files we will mentioned in this file will get pushed / ignored during build

---working with APIs---

FROM python

WORKDIR /myapp

COPY ./api_demo.py .

RUN pip install requests.

CMD ["python", "api_demo.py"]


---
docker pull mysql                  --------> pull image from docker repository. 

docker run -d --env MYSQL_ROOT_PASSWORD="root" --env MYSQL_DATABASE="userinfo" --name mysqldb mysql   -----> configure mysql docker container

docker inspect mysqldb     --------> to inspect the container. It can use to copy IP and other details requied


docker start mysqldb      ------> to start the mysql container.


docker network create my-net  ----> Create network in docker 

docker network ls    ------> To list the networks 

docker run -d --env MYSQL_ROOT_PASSWORD="root" --env MYSQL_DATABASE="userinfo" --name mysqldb --network my-net mysql   -----> assign network

docker run -it --rm --network my-net d9867bab31e8       ------> assign the network. 

-------docker compose--------

services:
  mysqldb:
    image: 'mysql:latest'
    environment:
      - MYSQL_ROOT_PASSWORD="root"
      - MYSQL_DATABASE="userinfo"
    container_name: "mysqldb"

---------------

docker-compose up   ------> start -- it will pull and run the image 

docker-compose down   ------ stop the container.

docker-compose up -d  -----> start docker compose in detach mode 

-----------------running both containers togather -----------
services:
  mysqldb:
    image: 'mysql:latest'
    environment:
      - MYSQL_ROOT_PASSWORD="root"
      - MYSQL_DATABASE="userinfo"
    container_name: "mysqldb"

  mypythonapp:
     build: ./

----------------------------------------------

services:
  mysqldb:
    image: 'mysql:latest'
    environment:
      - MYSQL_ROOT_PASSWORD="root"
      - MYSQL_DATABASE="userinfo"
    container_name: "mysqldb"
    healthcheck:
      test: ['CMD', 'mysqldb', 'ping', '-h', 'localhost']
      timeout: 40s
      retries: 10

  mypythonapp:
     build: ./
     container_name: mypyapp
     depends_on:
      mysqldb:
        condition: service_healthy
     stdin_open: true
     tty: true

-----------------------------------------

docker-compose run mypythonapp   ---------------> Run perticular service in docker file 

docker-compose down -v ---> remobe volumes network etc while bringing down the container