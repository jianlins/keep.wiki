#Installation:
##Ubuntu install Short cut:
Create a file “installkeep.sh” under installation directory
Add following code into the file

` # install dependencies`

`sudo apt-get install git mongodb ruby rubygems npm mysql-server python-pip  python-virtualenv libmysqlclient-dev libxml2-dev libxslt-dev robomongo mysql-workbench -y`

`sudo pip install virtualenv`

`sudo pip install virtualenvwrapper`

`sudo gem install compass`

`sudo npm install -g bower`

`sudo bower install`

`sudo npm install -g grunt`

 `# get source code`

`git clone https://github.com/DHLabs/keep.git`

`cd keep`

`sudo npm install`

 `# build front end`

`grunt build`

 `# enable virtualenvwrapper`

`source /usr/local/bin/virtualenvwrapper.sh`

`mkvirtualenv dhlab_backend`

 `# setup backend-environment`

`sudo pip install -r deps.txt`

`git submodule init`

`git submodule update`

`python keep_backend/manage.py syncdb`

`python keep_backend/manage.py migrate`

`fab restore_db`

`python keep_backend/manage.py runserver`

Run the script using:  ./installkeep.sh

#Setting Up Your Dev Environment
Install 
MongoDB ( http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/ )

MySQL ( https://help.ubuntu.com/13.10/serverguide/mysql.html )

MySQL workbench

Robomongod

Python 2.7 ( http://www.python.org )

Ruby & Rubygem (https://help.ubuntu.com/community/RubyOnRails#Get_Ruby)

Git

Python Virtual Environment

pip (http://www.pip-installer.org/en/latest/installing.html)

virtualenv ( http://pypi.python.org/pypi/virtualenv )

virtualenvwrapper ( http://www.doughellmann.com/projects/virtualenvwrapper )



`sudo apt-get install git mongodb ruby rubygems npm mysql-server python-pip  python-virtualenv libmysqlclient-dev libxml2-dev libxslt-dev robomongo mysql-workbench -y`

`sudo pip install virtualenv`

`sudo pip install virtualenvwrapper`


#Frontend Dev Environment
You must setup Frontend Dev even if you're only doing backend development. The Front-end development environment will set up the resources needed to compile and minify your frontend assets. To correctly ensure that you have a working local development environment, follow these instructions:
##Install Ruby & RubyGems
After installing Ruby, run the following command to install the first set of front-end dependencies.
##Install compass (an open-source CSS Authoring Framework)

`gem update --system && gem install compass`

##Install Node.js requirements
Make sure you are in the root of the project where the package.json file is located.(Install the dependencies in the local node_modules folder.)

`npm install`

##Install Bower Javascript/CSS dependencies
Next we make sure bower ( a javascript/css package manager ) is installed and accessible globally. You may need admin access to install globally.

`sudo npm install -g bower`

`bower install `(Using the dependencies listed in the current directory's bower.json to install packages and dependencies)

##Install Grunt
Grunt is a tool to automate the repetitive tasks like minification, compilation, unit testing, linting, etc, the easier your job becomes.

`sudo npm install -g grunt`

##Build Front-End
Finally, we used the tools we have just installed to build our javascript/css files. When the build task is completed, grunt will watch for changes in the frontend directory and rebuild when necessary.

`grunt build`

#Backend Dev Environment
##Create your development workspace

`source /usr/local/bin/virtualenvwrapper.sh `

(alternatively, Add this line to the end of ~/.bashrc so that the virtualenvwrapper commands are loaded.
 /usr/local/bin/virtualenvwrapper.sh)

`mkvirtualenv dhlab_backend`

`pip install -r deps.txt`

##Initializing Submodules

`git submodule init`

`git submodule update`

#Startup MongoDB
Run mongod to ensure MongoDB is running

`mongod`

#Setting up the Databases
The default database is mongodb + sqlite (stored in keep_backend/local.db). If you need MySQL +mongodb, then you need to edit the keep_backend/settings/defaults/database.py (before you run the command to initiate the KEEP database, you need to set up the MySQL database first, see the next section: Set up MySQL for KEEP)
Replace the following: 
`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.sqlite3',`
        `'NAME': 'local.sqlite',`
    `}`
`}`

with: 

`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.mysql', `
        `'NAME': 'clinic',`
        `'USER': 'your username',`
        `'PASSWORD': 'your password',`
        `'HOST': 'localhost',   # Or an IP Address that your DB is hosted on`
        `'PORT': '3306',`
    `}`
`}`
#Initiate the database

`python keep_backend/manage.py syncdb`

`python keep_backend/manage.py migrate`

`fab restore_db`

Note: on a syncdb command, Django will ask you to create a superuser. Create one, and use these as your login credentials for the Logging in portion.