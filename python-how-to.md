## Create a virtual environment 
 * In the directory with a codebase - run the following command to create a new directory for all the dependencies

```
#!bash
 python3.7 -m venv venv
```

or

```
#!bash

python3 -m venv /path/to/new/virtual/env
```

* Activate the environment

```
#!bash
. venv/bin/activate 
```

* Install all the requirements

```
#!bash
pip install -r requirements/dev.txt
```

## Virtualenv ##

* Verify that the package is installed

```
#!bash
python3 virtualenv env
```

```
#!bash
 pip3 install --user --upgrade virtualenv
```

```
#!bash
 virtualenv env
```

###Package management###


* Save all packages in the file

```
#!bash

 $pip freeze > requirements.txt
```
* Install all the packages

```
#!bash

pip install -r requirements.txt
```

* Find out information about individual packages

```
#!bash

pip show <packagename>
```


##Airflow##


```
#!bash

cat $AIRFLOW_HOME/airflow-webserver.pid | xargs kill -9

nohup airflow webserver $* >> ${AIRFLOW_HOME}/logs/webserver.logs 2>&1 &

nohup airflow scheduler >> ${AIRFLOW_HOME}/logs/scheduler.logs 2>&1 &

airflow resetdb
```


## Setting up ML environment ##


```
#!bash
pip3 install --upgrade jupyter matplotlib numpy pandas scipy scikit-learn
```
* To check if all the packages have been installed

```
#!bash
python3 -c "import jupyter, matplotlib, numpy, pandas, scipy, sklearn"
```

There should be no output and no error. Now you can fire up Jupyter by typing

## Airflow installation ##


```
#!bash

python3.7 -m venv venv
. venv/bin/activate 

export SLUGIFY_USES_TEXT_UNIDECODE=yes
export AIRFLOW_GPL_UNIDECODE=yes


pip3 install apache-airflow
pip3 install pymysql
pip3 install mysqlclient
pip3 install apache-airflow[crypto,celery,mysql,postgres,redis,mongo,gcp_api]
```
### If we want MySQL as a backend ###

Run 

```
#!bash
# Run Airflow a first time to create the airflow.cfg configuration file and edit it.
airflow version

vim $AIRFLOW_HOME/airflow.cfg

sql_alchemy_conn = mysql+pymysql://airflow:airflow@localhost:3306/airflow

airflow initdb
```

* Run airflow webserver in the background. Default server configuration is defined in airflow.cfg file

```bash
    nohup airflow webserver $* >> ${AIRFLOW_HOME}/logs/webserver.logs 2>&1 &
```

* In $AIRFLOW_HOME directory - run the scheduler in the background

```bash
    nohup airflow scheduler >> ${AIRFLOW_HOME}/logs/scheduler.logs 2>&1 &
```
To set-up a [docker with MySQL](https://severalnines.com/blog/mysql-docker-containers-understanding-basics)

```
#!bash

 docker run --name=test-mysql -e MYSQL_ROOT_PASSWORD='root' -e MYSQL_USER='airflow' -e MYSQL_PASSWORD='airflow' -e MYSQL_DATABASE='airflow'  -p 3307:3306 mysql:5.7

```

```
#!sql

mysql -u root -p
mysql> CREATE DATABASE airflow CHARACTER SET utf8 COLLATE utf8_unicode_ci;
mysql> create user 'airflow'@'localhost' identified by 'airflow';
mysql> grant all privileges on * . * to 'airflow'@'localhost';
mysql> flush privileges;
```

 pip3 install pyOpenSSL
brew install --upgrade openssl

brew unlink openssl && brew link openssl --force
export PKG_CONFIG_PATH="/usr/local/opt/openssl/lib/pkgconfig"