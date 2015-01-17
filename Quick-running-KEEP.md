Create a script run.sh under KEEP's root directory (assuming is under ~/Keep/keep/). Copy following code into the script file: 

`source /usr/local/bin/virtualenvwrapper.sh `

`workon dhlab_backend`

`cd ~/Keep/keep/`

`python keep_backend/manage.py runserver`

In the command line, use 

`cd ~/Keep/keep/`

`./run.sh`

the django server with KEEP will be running. Don't close the terminal till you want to stop the server.




