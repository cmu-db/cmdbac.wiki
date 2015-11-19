As you can see, the organization of the project is as follows:
```
ROOT
|-- cmudbal (Django project for the whole site)
|-- library (Django app for the library of database applications)
|-- blog (Django app for the blog of the site)
|-- core
    |-- 
|-- scripts
    |-- crawl_repos.py (Python script for crawling applications from Github or BitBucket)
    |-- deploy_repos.py (Python script for deploying crawled applications)
|-- tools
    |-- main.py (Command line tool for running benchmark using CMUDBAL)
|-- vagrant
    |-- Vagrantfile_example

