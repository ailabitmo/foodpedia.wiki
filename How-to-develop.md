# How to develop
## Parser
### How to run parser
```bash
sudo docker pull chistyakov/foodpedia_goodsmatrix_parser
touch "$(pwd)"/result.ttl
sudo docker run --rm \
-e "yandexapikey=<yandex_translate_api_key>" \
-v "$(pwd)"/result.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser <category>
```
The <yandex_translate_api_key> is used to translate food's name an description with help of Yandex Translate API.
You can find it in Basecamp:

Use category's name from goodsmatrix's URL.
##### example: how to parse the Milk category
Milk products category's URL: http://goodsmatrix.ru/goods-catalogue/Milk.html
```bash
touch milk.ttl
sudo docker run --rm \
-e "yandexapikey=<yandex_translate_api_key>" \
-v "$(pwd)"/milk.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser Milk
```
### Development cycle for parser
```bash
#1. Take the latest sources and docker container
git clone git@github.com:ailabitmo/foodpedia.git && cd ./foodpedia
sudo docker pull chistyakov/foodpedia_goodsmatrix_parser
#2. Make your changes
#3. Build image
sudo docker build -t chistyakov/foodpedia_goodsmatrix_parser ./foodpedia-parser-v2
#4. Run unit tests:
sudo docker run --rm \
-v "$(pwd)"/foodpedia-parser-v2/:/usr/local/src/foodpedia-parser-v2/ \
chistyakov/foodpedia_goodsmatrix_parser -u
#5. Run manual integration test
touch integration_test_result.ttl
sudo docker run --rm \
-e "yandexapikey=<yandex_translate_api_key>" \
-v "$(pwd)"/foodpedia-parser-v2/:/usr/local/src/foodpedia-parser-v2/ \
-v "$(pwd)"/integration_test_result.ttl:/upload/dump.ttl \
chistyakov/foodpedia_goodsmatrix_parser <category>
#Check the integration_test_result.ttl`
#6. If tests passed, commit changes
#7. Check that the Jenkins job [foodpedia_parser_build_docker_image](http://109.234.34.200:8080/job/foodpedia_parser_build_docker_image/) finished successfully
#8. Take the latest image from docker hub
sudo docker pull chistyakov/foodpedia_goodsmatrix_parser