## Install Requirements   
##### Software 
Please install the following softwares:                                 
* virtualbox
* python
* vagrant
* unzip
* pip

##### Python Packages
- Use pip to install the required python packages:
```sh
sudo pip install -r requirements.txt     
```

## Setup Database                                                               

- Create an database with utf8 character set. (especially these columns need utf8: character set. repository.description, repository.homepage, attempt.log)

- Rename `cmudbac/settings_example.py` to `cmudbac/settings.py`, and set DATABASE configurations of this file according to your database.        

- Migrate database and load initial data:
```sh
python manage.py migrate
python manage.py loaddata library/fixtures/*.json
```

## Website                                                                      
- Start the web server
```sh
python manage.py runserver 0.0.0.0:8000                                         
```