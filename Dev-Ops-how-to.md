[TOC]

## Python Build Tools ##

[Conda Tools](https://github.com/conda-tools)

###

#!bash
conda build condabuild_sample
conda install --use-local condabuild_sample

```

## Git ##

### Cheat sheet ###

* __git status__ 

* __git checkout -- file__ Overrides unstaged file

* __ git commit -am "Testing"__

### Commit history ###
* __git log__
* __git log --oneline__
* __git log --oneline test_status_file.txt__ History for a single file
* __ git log --oneline -n 2__ History for the last commits
* __git log --oneline__ is the same as * __git log --oneline master__
* __git log --oneline origin/master__

### Pushing to remotes ###
* __git remote
* __git remote -v__ Shows all remotes associated with the branch
* __git push origin master__ This command works if you have access and nobody has modified the code
* __git remote show origin__

### Merging ###

* When you __git fetch__ - you don't merge, you local change will be one or few commits behind. __get pull__ means __git fetch__ plus __git merge__ . If you do fetch and merge - you will do fast-forward merge.

* __git diff master demo-branch__
* __git merge demo-branch master__ Merging a source into the target. There is a condition for the fast-forward change - the target branch should not have changes.

```
#!bash
Updating c564b48..0a370f5
Fast-forward
 test_ff_merge_file | 1 +
 1 file changed, 1 insertion(+)
```
There 2 important aspects about a fast-forward merge
* Branching fact is not preseved in commit history
* Target branch should not have any changes

<br/>

When you do a No-Fast-Forward merge - a merge/commit happens. 

* __git merge demo-branch master --no-ff__. You have to make a note in VIM 

```
#!bash
Merge made by the 'recursive' strategy.
 test_ff_merge_file | 2 ++
 1 file changed, 2 insertions(+)
```
After the merge, it will not be on the same level as we will have a "Merge branch ... blah ... blah". The branch is preserved.
* __ git log --oneline --decorate --graph__

```
#!bash

*   32acf76 (HEAD -> master) Merge branch 'demo-branch' no-ff
|\  
| * fcae87b (demo-branch) commit 3 from demo-branch
| * 500cfb6 commit 2 from demo-branch
|/  

```
</br>
* If __git diff master demo-branch__ Will show a conflict - we should implement a __3 way merge__

```
#!bash

@@ -4,4 +4,3 @@ line 2
 line 3
 line 4
 line 5
-line 5 
```


```
#!bash

Auto-merging test-3way-merge-file
CONFLICT (content): Merge conflict in test-3way-merge-file
Automatic merge failed; fix conflicts and then commit the result.
```

After the conflict is resolved in __vi__, do the commit
* __git commit -am "Resolving merge conflict"__

This will result in


```
#!bash

*   b0344f4 (HEAD -> master) Resolving merge conflict
|\  
| * 02dbdaa 3-way merge: commit from demo branch
* | 54a54de 3-way merge: commit from master branch
* | 8c40214 3-way merge: commit from master branch
|/  
```

### Branching ###

* __git branch__ Lists local branches
* __git branch -a__ Lists all - remote and local
* __git branch demo-branch-1__

* __get checkout demo-branch-1__ Switching to the branch
* __git checkout -b demo-branch-3__ Creates and switches to it

* __git branch -m demo-branch-1 demo-branch-2__ Renaming the branch
** __git branch -d demo-branch-1__ Safe deletion. It will not delete if there are unmerged changes
** __git branch -D demo-branch-1__ Forced deletion. It will not delete if there are unmerged changes

## Databases ##

Import large file into mysql

```
#!sql

set global net_buffer_length=1000000; --Set network buffer length to a large byte number

set global max_allowed_packet=1000000000; --Set maximum allowed packet size to a large byte number

SET foreign_key_checks = 0; --Disable foreign key checking to avoid delays,errors and unwanted behaviour

SET GLOBAL log_bin_trust_function_creators = 1;

source file.sql --Import your sql dump file

SET foreign_key_checks = 1; --Remember to enable foreign key checks when procedure is complete!
```

Check Database size

```
#!sql
SELECT table_schema AS "Database", 
ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" 
FROM information_schema.TABLES 
GROUP BY table_schema;

```

# Docker #

## Building an image ##
After a Dockerfile is created, we can build it with a tag </br>
Building a docker image from the Dockerfile using the tag flag

```
#!bash
docker build -t flask_app:0.1 .
docker build --tag yevdeveloper/test-ml-score-api .
```
`this is code command`

List available images

```
#!bash

docker image ls 
```

By typing docker images we can see that the image was successfully created. Then let’s run the container specifying the port that will be mapped (-p) and using the -d flag, which means detached, so that the terminal does not get stuck. We must also pass the name and tag of the image as parameter (flask_app:0.1).

```
#!bash
docker run -d -p 5000:5000 flask_app:0.1
# run and remove container if it is already running
docker run --rm --name test-api -p 5000:5000 -d yevdeveloper/test-ml-score-api
```

To stop a container

```
#!bash
docker stop container_name
docker stop container_id

```

Removing a container
```
#!bash
docker rm container_name
docker rm container_id
```

Removing an image
```
#!bash
docker rmi flask_app:0.1
```

### Basic commands ###

```
#!bash

# Build a Docker image
$ docker build -t [image_name]:[tag] .
# Run a Docker container specifying a name
$ docker run --name [container_name] [image_name]:[tag]
# Fetch the logs of a container
$ docker logs -f [container_id_or_name]
# Run a command in a running container
$ docker exec -it [container_id_or_name] bash
# Show running containers
$ docker ps
# Show all containers
$ docker ps -a
# Show Docker images
$ docker images
# Stop a Docker container
$ docker stop [container_id_or_name]
# Remove a Docker container
$ docker rm [container_id_or_name]
# Remove a Docker image
$ docker rmi [image_id_or_name]
```

### Useful command
```
#!bash
# Stop all running containers
$ docker stop $(docker ps -q)
# Remove all containers
$ docker rm $(docker ps -aq)
# Remove all images
$ docker rmi $(docker images -aq)

```

```
#!bash

docker pull ubuntu
```
Allows to connect to an image as if it was a virtual machine interactively

```
#!bash

docker run -it ubuntu /bin/bash
root@d7359fa0f8d5:/# 
root@d7359fa0f8d5:/# exit
```

To check if the container is running

```
#!bash
docker ps
docker ps -a 
```
The only difference b/w a container and an image is a top writable layer. In order to create a new image out of the container we need 

```
#!bash

Yevgeniys-iMac:~ yevgeniy$ docker commit aa3102ba7201 my-ubuntu
sha256:b833f206dcd34acdbbe928c38d883198bf8d0d959c1dcd35322865480493eb99
```

```
#!bash

REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-ubuntu           latest              b833f206dcd3        21 seconds ago      87.5MB
ubuntu              latest              20bb25d32758        2 days ago          87.5MB
```
To check the difference b/w my image and ubuntu image, we need to inspect each layer by running

```
#!bash

docker history ubuntu
docker history my-ubuntu
```
### Running a container ###

The following command runs a container interactively allocating 

### Run vs Exec ###

Use either docker run or use docker exec with the -i (interactive) flag to keep stdin open and -t to allocate a terminal.


```
#!bash

docker exec -i -t 665b4a1e17b6 /bin/bash #by ID
docker exec -i -t name /bin/bash #by Name
```

```
#!bash

docker run -i -t <docker-image> or docker run -it  <docker-image> 
Yevgeniys-iMac:~ yevgeniy$ docker run -i -t ubuntu
root@f2193623088c:/# 
```
We can leave the container to run in the background

```
#!bash

docker run -d jenkins
.....
Digest: sha256:eeb4850eb65f2d92500e421b430ed1ec58a7ac909e91f518926e02473904f668
Status: Downloaded newer image for jenkins:latest
8781afb8b62bfa7509104c52f0a975d9d46eae251b8e16402c11b7c4edf2553b
```

The output of this command is a hash which is related to the container id. But the browser locally will not able to access the container port 8080. We need to bind the container port to the local ones. We need to stop the container to do that.

* Stop container - Send SIGTERM to the main process within the container, wait for it to finish send SIGKILL

* Kill the container - Send SIGTERM to the main process within the container. Wait for it to finish. Force immediate exit without being able to save state.

<br/>
We can just provide a few characters from the container id

```
#!bash
docker kill 878

```

We might kill a "dead" container to remove the layer.

```
#!bash

docker rm 878
```
To remove all containers and images

```
#!bash

# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
```


To map localhost to the container ones

```
#!bash

Yevgeniys-iMac:~ yevgeniy$ docker run -p 8081:8080 -p 50001:50000 -d jenkins
d46f3f36d8b38a881a900954fb12370a3720d9fc1e751490d1cdcd8b8c4df178

```
We can fetch logs from the container

```
#!bash

docker log <container id, or few characters>
```

We can pass environment variables to an application running inside the container. In general, there are three ways to configure the application in Docker container:
<br/>
* Env variables
* Volume with data
* Configuration from network

* __docker system prune__ Remove all unused objects

[How to remove docker objects](https://linuxize.com/post/how-to-remove-docker-images-containers-volumes-and-networks/)

<br/>

### Configuring MySQL ###


```
#!bash

docker run --name=test-mysql mysql

```
Let’s try to fix this by specifying one of the environment variables. Prior to that, we might have to remove a container with the same name:

```
#!bash

docker rm test-mysql
```
In the docker inspect mode, find Env variable in the JSON document. In our case *MYSQL_ROOT_PASSWORD*


```
#!bash

docker run --name=test-mysql --env="MYSQL_ROOT_PASSWORD=admin" mysql
```
We are going to be stuck in the interactive command prompt mode. n another terminal, stop the running container and run it again in detach mode (running as background)


```
#!bash

docker stop test-mysql
docker rm test-mysql
docker run --detach --name=test-mysql --env="MYSQL_ROOT_PASSWORD=mypassword" mysql
ebef7493ad8e65e39e21ebe77432242d7a9402bfb2bfbff2f6940036a7822098
```

In order to connect, we can run to lookup the “IPAddress” line, which in our case is  "IPAddress": "172.17.0.3

```
#!bash

docker inspect test-mysql  | grep IPAddress
```

### Load database tables ###
mysql:
    image: mysql:5.7
    command: mysqld --user=root
    volumes:
      - ./mysql-dump:/docker-entrypoint-initdb.d
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}

## MongoDB ##

* __mongod --port 27017 --dbpath /data/db__ Start the database
* __mongo --port 27017__ Connect to the instance
* To add a new user


```
#!bash

use admin
db.createUser(
  {
    user: "admin",
    pwd: "password123",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" }, 
             { role: "dbAdminAnyDatabase", db: "admin" }, 
             { role: "readWriteAnyDatabase", db: "admin" } ]
  }
)
```
* __mongod --auth --port 27017 --dbpath /data/db__
* __mongo --port 27017 -u "admin" -p "password123" --authenticationDatabase "admin"


## OpenShift ##

```
#!bash

oc login https://192.168.99.100:8443 --token=  </br>

oc login -u developer -p developer </br>
oc login -u admin:admin </br>
oc whoami -t # get a token </br>

oc status </br>
oc new-project my-project </br>

curl -k  https://192.168.99.100:8443/oapi/v1/projects -H "Authorisation: Bear jt-DHBwHEi51iPIbtyoDuEpJBczOtvoEKEcZusFJsgU" </br>

oc get projects </br>
oc get users </br>

# adding user to be a cluster admin </br>
oc adm policy add-cluster-role-to-user cluster-admin admin </br>

# Adding a stream - item to a catalogue
oc create -f https://raw.githubusercontent.com/getwarped/s2i-minimal-notebook/master/image-streams.json </br>

```

