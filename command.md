## PUSH

docker tag surest-python-api registry.cn-hangzhou.aliyuncs.com/surest-feng/test-python:0827
docker push registry.cn-hangzhou.aliyuncs.com/surest-feng/test-python:0827

## PULL

docker pull registry.cn-hangzhou.aliyuncs.com/surest-feng/test-python:0827

docker run -d -p 9101:9101 --name python-api-service registry.cn-hangzhou.aliyuncs.com/surest-feng/test-python:082701
