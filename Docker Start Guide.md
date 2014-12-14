A new [Zero to Docker](https://github.com/Netflix-Skunkworks/zerotodocker) project has been released which tracks the Dockerfiles used to create official Netflix OSS containers on [Docker Hub](https://registry.hub.docker.com/repos/netflixoss/).

The Edda container provides an `edda.properties` template that drops the default MongoDB configuration in favor of using DynamoDB for leader election and S3 for persistent storage of the crawl results.
