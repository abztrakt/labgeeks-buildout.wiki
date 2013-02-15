go to whatever directory you want to put labgeeks in

git clone git://github.com/abztrakt/labgeeks-buildout.git

apt-get install mysql-server libmysqlclient-dev git-core build-essential python-setuptools python-dev libapache2-mod-wsgi

easy_install virtualenv

make project a virtual env (virtualenv labgeeks-buildout)

cd labgeeks-buildout, source bin/activate, python bootstrap.py  (if you get an attribute error here, try pip install distribute)

buildout

cp sample_local_settings.py local_setting.py --> edit local_settings.py

changes in local_settings.py:
PATH_TO_APP
ADMINS
DATABASES


if using mysql:
***
enter mysql prompt, create database corresponding to name entered in local_settings.py

register the db user you specified in local_settings.py with the database.  Enter the mysql prompt and execute this query:

`GRANT ALL PRIVILEGES ON (insert name).* TO '(insert user)'@'localhost' IDENTIFIED BY '(insert password)' WITH GRANT OPTION;`
***
syncdb, migrate, test (in the new labgeeks, the binary 'labgeeks' performs the same function as 'python manage.py')

fork all labgeeks apps and labgeeks-buildout from [abztrakt](http://github.com/abztrakt)

in each app (located in labgeeks-buildout/src) and in labgeeks-buildout, set remotes for the repo

`git remote add remotename git@github.com:yourgithubname/reponame`