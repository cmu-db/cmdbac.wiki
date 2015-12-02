# Confugrations   

## Configure Database                                                               

- Create an database with utf8 character set. (especially these columns need utf8: character set. repository.description, repository.homepage, attempt.log)

- Rename `cmudbal/settings_example.py` to `cmudbal/settings.py`, and set DATABASE configurations of this file according to your database.        

- Migrate database and load initial data:
```sh
python manage.py migrate
python manage.py loaddata library/fixtures/*.json
```

## Crawler and Deployer                                                         

##### Repository Crawler                                                          
- Start the repository crawler:
```sh
python scripts/crawl_repos.py
```

##### Repository Deployer                                                         
- Start the repository deployer:
```sh
python deploy_repos.py
```                        

## Website                                                                      
- Start the web server
```sh
python manage.py runserver 0.0.0.0:8000                                         
```