NOTE: THIS STUFF IS IN DEVELOPMENT. DO NOT USE

# Create Python 3 Virtual Environment

- Setup a python virtual environment for your local instance of fopdw.
   - ```cd ~/fopdw```
   - ```python3 -m venv venv```

- ```source ./venv/bin/activate```

# Install Django
- ```pip install django```

# Create the Django Project
- ```cd ~/fopdw```
- ```django-admin startproject fopdw .``` - Create the fopdw web application in the current directory.
   - TBD - I think this is were one would clone git and download the fopdw code
   - Turn on the web interface so you can browse the Django app from outside the machine.
      - vim fopdw/fopdw/settings.py - Edit the following line and replace 10.0.0.22 with the IP of your fopd machine's IP address: ```ALLOWED_HOSTS = ["localhost","10.0.0.22"]```
   - ```cd ~/fopdw/```
   - ```python manage.py migrate```
   - ```python manage.py runserver 0.0.0.0:8080``` - Turn the Django server on so you can test access to fopdw
   - Browse to your fopdw using a URL like http://10.0.0.22:8080 where 10.0.0.22 is replaced by your fopdw machine's IP address. You should see something like what is depicted below: ![Django Installation Fresh Install web site](https://github.com/ferguman/docs/blob/master/fopdw/DjangoInstallTest.jpeg)

# Create the "op" Application
- ```cd ~/fopdw```
- ```mkdir apps```
- ```mkdir apps\op```
- ```python manage.py startapp op apps/op```


 