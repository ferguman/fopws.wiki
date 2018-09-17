NOTE: THIS STUFF IS IN DEVELOPMENT. DO NOT USE

# Create Python 3 Virtual Environment

- Setup a python virtual environment for your local instance of fopd.
   - ```cd ./fopd```
   - ```python3 -m venv venv```

- ```source ./venv/bin/activate```

# Install Django
- ```pip install django```
- ```django-admin startproject fopdw``` - Create the fopdw web application
   - TBD - I think this is were one would clone git and download the fopdw code
   - Turn on the web interface so you can browse the Django app from outside the machine.
      - vim fopdw/fopdw/settings.py - Edit the following line and replace 10.0.0.22 with the IP of your fopd machine's IP address: ```ALLOWED_HOSTS = ["localhost","10.0.0.22"]```



 