The [Zero to Docker](https://github.com/Netflix-Skunkworks/zerotodocker) project tracks the Dockerfiles used to create official Netflix OSS containers on [Docker Hub](https://registry.hub.docker.com/repos/netflixoss/).

The Edda container provides an `edda.properties` template that drops the default MongoDB configuration in favor of using DynamoDB for leader election and S3 for persistent storage of the crawl results.  The launch technique for this container allows for the injection of AWS keys through the template file for non-production testing purposes, although using on-instance keys from an IAM role would be more secure.

```
# build command
docker build -t netflixoss/edda $DOCKERFILE_HOME

# interactive run command
docker run --name edda -v `pwd`/edda.properties:/tomcat/webapps/ROOT/WEB-INF/classes/edda.properties netflixoss/edda:latest

# detached run command
sudo docker run -d --name edda -v `pwd`/edda.properties:/tomcat/webapps/ROOT/edda.properties netflixoss/edda:latest

# interactive bash shell
sudo docker exec -it edda bash
```
