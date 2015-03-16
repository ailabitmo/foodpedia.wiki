# How to deploy FOODpedia
## Locally
### Pre-requirements

You need to have [Git](http://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Docker](https://docs.docker.com/installation/#installation) and [Docker Compose](http://docs.docker.com/compose/install/) installed.
### Deployment
```bash
#1. take the latest sources
git clone git@github.com:ailabitmo/foodpedia.git && cd ./foodpedia
#2. build .war for home page
export M2_REPO=~/.m2/repository/
sudo -E ./foodpedia-home/build.sh development
#3. up whole foodpedia
sudo docker-compose -f docker-compose-development.yml pull
sudo docker-compose -f docker-compose-development.yml up -d
#4. test foodpedia.tk
curl http://localhost
```

### Development cycle for the homepage application
[Deploy foodpedia localy](#how-to-deploy-foodpedia-localy)
```bash
#5. make changes in sources
#6. build .war for home page
sudo -E ./foodpedia-home/build.sh development
#7. rebuild the home image
sudo docker-compose -f docker-compose-development.yml build
#8. restart only home and pathrouther services
sudo docker-compose -f docker-compose-development.yml up -d --no-deps home pathrouter
#9. test changes
curl http://localhost
#10. repeat steps 5 -- 9
#11. commit changes localy
git commit -a -m "some changes"
#12. wait until jobs foodpedia_home_build_war, foodpedia_home_build_testing_docker_image and foodpedia_home_deploy_on_test_server will be finished
#13. test changes on the test server
curl http://109.234.34.200/
#14. if test passed -- deploy to production
```

## In production
### How to deploy from scratch
```bash
# get docker-compose.yml and ./upload directory from sources
git clone https://github.com/ailabitmo/foodpedia.git
cd ./foodpedia
# put the latest data dump to the ./upload directory e.g. with the command
wget --directory-prefix=upload \
http://109.234.34.200:8080/job/foodpedia_parser_run/lastSuccessfulBuild/artifact/upload/Foodstuffs.ttl
# pull latest docker images from dockerhub
sudo docker-compose pull
# up whole application
sudo docker-compose up -d
sudo docker-compose logs
# test foodpedia.tk
curl http://foodpedia.tk
```
#### How to update one service
```bash
# update docker-compose.yml
cd ./foodpedia && git pull
# pull latest containers:
sudo docker-compose pull
# re-build containers which are not pulled from docker hub.
# TODO: check if this step is really needed
sudo docker-compose build
# up only needed service
# e.g. for home:
sudo docker-compose up -d --no-deps home pathrouter
sudo docker-compose logs
```

#### If something went bad
```bash
# stop all started containers
sudo docker-compose stop
# remove all containers
sudo docker-compose rm
# pull latest containers
sudo docker-compose pull
# build needed containers
sudo docker-compose build
# put dump to ./update/ directory
# up all services
sudo docker-compose up -d
# monitor logs
sudo docker-compose logs
```

### How to upload a data dump to endpoint
#### via docker (on container's start):
place the dump to the directory ./foodpedia/upload/ before running the endpoint service

#### via docker:
after running the endpoint container place the dump to the directory ./foodpedia/upload/
then execute:
```bash
sudo docker exec \
"$(sudo docker-compose -f docker-compose-development.yml ps -q endpoint)" \
sh ./upload_dump.sh
```

#### via web virtuoso's web interface:
go ot http://localhost/conductor
use the [Conductor "Quad Store Upload" tab](http://docs.openlinksw.com/virtuoso/htmlconductorbar.html#rdfadm) feature