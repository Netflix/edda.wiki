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

The minimal `edda.properties` template is listed below.  The accessKey, secretKey and bucket configuration options should be replaced with appropriate values prior to copying the file into the container.

```
edda.region=us-east-1

edda.aws.accessKey=yourAccessKey
edda.aws.secretKey=yourSecretKey

edda.collection.aws.stacks.refresh=3600000
edda.collection.cache.refresh=30000
edda.collection.jitter.enabled=false
edda.collection.refresh=120000

edda.bean.argPattern=[^a-zA-Z0-9_]

edda.datastore.class=IGNORE
edda.elector.class=com.netflix.edda.aws.DynamoDBElector
edda.elector.dynamodb.account=
edda.elector.dynamodb.leaderTimeout=60000
edda.elector.dynamodb.tableName=edda-leader
edda.elector.dynamodb.readCapacity=5
edda.elector.dynamodb.writeCapacity=1

edda.datastore.current.class=com.netflix.edda.aws.S3CurrentDatastore
edda.s3current.account=
edda.s3current.table=edda-s3current-collection-index-dev
edda.s3current.readCapacity=10
edda.s3current.writeCapacity=1
edda.s3current.bucket=yourUniqueBucket
edda.s3current.locationPrefix=edda/s3current/dev
```

