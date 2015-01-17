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

For more detailes, please refers to https://github.com/jianlins/keep/blob/master/KEEP%20reference.doc