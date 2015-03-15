# How to develop
## Parser
### How to run parser
```bash
touch "$(pwd)"/result.ttl
sudo docker run --rm \
-v "$(pwd)"/result.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser <category>
```
Use category's name from goodsmatrix's URL.
##### example: how to parse the Milk category
Milk products category's URL: http://goodsmatrix.ru/goods-catalogue/Milk.html
```bash
touch milk.ttl
sudo docker run --rm \
-v "$(pwd)"/milk.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser Milk
```
### Development cycle for parser
```bash
#1. Take the latest sources
git clone git@github.com:ailabitmo/foodpedia.git && cd ./foodpedia
#2. Make your changes
#3. Run unit tests:
sudo docker run --rm \
-v "$(pwd)"/foodpedia-parser-v2/:/usr/local/src/foodpedia-parser-v2/ \
chistyakov/foodpedia_goodsmatrix_parser -u
#4. Run manual integration test
touch integration_test_result.ttl
sudo docker run --rm \
-v "$(pwd)"/foodpedia-parser-v2/:/usr/local/src/foodpedia-parser-v2/ \
-v "$(pwd)"/integration_test_result.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser <category>
#Check the integration_test_result.ttl`
#5. If tests passed, commit changes
#6. Check that the Jenkins job [foodpedia_parser_build_docker_image](http://109.234.34.200:8080/job/foodpedia_parser_build_docker_image/) finished successfully
#7. Take the latest image from docker hub
sudo docker pull chistyakov/foodpedia_goodsmatrix_parser