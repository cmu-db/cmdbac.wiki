## Environments                                                                           

- Configure your vagrant file:
Rename `vagrant/Vagrantfile_example` to `vagrant/Vagrantfile` and modify the configurations if necessary.

- Start virtual machine:
```sh
vagrant up
```                                              
If the host machine is using proxy, please edit the script bootstrap.sh and set http_proxy to the proxy that is to be used. 

- Configure MySQL in Vagrant
Please follow the steps in https://gist.github.com/demagu/578f61998fa0d4ea75d8.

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