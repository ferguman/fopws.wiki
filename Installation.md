NOTE: THIS STUFF IS IN DEVELOPMENT. DO NOT USE

# Introduction
The software is intended for installation on an internet connected Ubuntu server that can be configured to allow incoming network requests.  Although this guide details all the steps necessary to get the service running on a public DNS it should not be considered complete or safe.  Running a safe, secure, robust internet connected service is way beyond the scope of this document.  It is assumed the end user of this software has the expertise necessary to operate the software and assumes all risk consequent to it's operation.

# Install nginx

   - Follow steps 1 and 2 at [How to install nginx on Ubunut 18](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04)

   - Create nginx proxy for fopdw
      - Create a new file /etc/nginx/sites-available/fopdw. Use this template for your new file and modify to fit your environment.

# Install Gunicorn





Goto [here](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu-18-04) and work through the procedure to the end of step 1. Don't proceed beyond step 1.

# Clone the fopdw Code
   - ```git clone https://github.com/ferguman/fopdw```

# Create Python 3 Virtual Environment for your local instance of fopdw
   - ```sudo apt install python3-venv```
   - ```cd ~/fopdw```
   - ```python3 -m venv fopdw```

# Install Python Libraries

   - ```source ./fopdw/bin/activate```
   - ```pip install wheel```
   - ```pip install -r requirements.txt``` 

# 




 