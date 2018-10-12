NOTE: THIS STUFF IS IN DEVELOPMENT. DO NOT USE

# Introduction
The software is intended for installation on an internet connected Ubuntu server that can be configured to allow incoming network requests.  Although this guide details all the steps necessary to get the service running on a public DNS it should not be considered complete or safe.  Running a safe, secure, robust internet connected service is way beyond the scope of this document.  It is assumed the end user of this software has the expertise necessary to operate the software and assumes all risk consequent to it's operation.

# Create Python 3 Virtual Environment

- Setup a python virtual environment for your local instance of fopdw.
   - ```cd ~/fopdw```
   - ```python3 -m venv venv```

# Install Python Libraries

   - ```source ./venv/bin/activate```
   - ```pip install pyscopg2``` - Postgresql driver




 