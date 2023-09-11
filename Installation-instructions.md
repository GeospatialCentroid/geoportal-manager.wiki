This program uses Postgres with PostGIS, Solr, and Python.
To install each of them in OSX use the instructions below.
Note that this is all done via the Terminal using the commands below

##### Installing Solr
```brew install solr```
And remember your solr password.

###### Start Solr
If not already started
```solr start```

####### Create the Solr core and enable the Solr schema
1. Go to http://localhost:8983/ and click the "No cores available button" on the bottom left.
2. Enter 'solr-blackligh-core' for both the name and instanceDir fields.
3. Navigate to the home directory for solr. Note this can be found from the solr Dashboard under the variable "-Dsolr.solr.home"
4. Using the contents of 'solr-blackligh-core.zip' place the scheme in the solr core directory
5. Execute ```solr restart``` in the Terminal

##### Installing postgres with PostGIS
Follow the instructions at https://morphocode.com/how-to-install-postgis-on-mac-os-x/

Create a database called 'geoportal' and a user called 'geoportal_admin' with a password of your choosing

###### Store your passwords as environment variables
To keep your password safe, this program uses environment variables.
from the Terminal enter
```touch ~/.bash_profile; open ~/.bash_profile```
Add the following lines to the open text document,
changing the text between the single quotes as appropriate.

```export GEOPORTAL_DB_PASS='YOUR DATABASE PASSWORD'```

```export SOLR_PASSWORD='YOUR SORL PASSWORD'```

```export SECRET_KEY='YOUR SECRET Key for Django'``` 

```export GOOGLE_ANALYTICS_ID='YOUR Google Analytics Measurement ID'``` 

see https://humberto.io/blog/tldr-generate-django-secret-key/ to generate Django Secret Key

Then in the terminal again enter
```source ~/.bash_profile```

###### Start postgres
If not already started
```pg_ctl -D /usr/local/var/postgres start```

##### Install Python
You'll need python version >3.
The following instructions explain how https://docs.python-guide.org/starting/install3/osx/

###### Setup the Python Virtual Environment
```virtualenv -p python3 venv```

###### Activate Virtual Environment
```source venv/bin/activate```

###### Install the dependencies in the Virtual Environment
In the Terminal with the virtual environment activated,
navigate to the directory of the program code and run
```pip install -r requirements.txt```

##### Create the database tables
```python manage.py migrate```

##### Create an Admin user
```python manage.py createsuperuser```

### Start the Geoportal application
```python manage.py runserver```
Your site can now be seen locally at http://localhost:8000/
but there aren't any records yet