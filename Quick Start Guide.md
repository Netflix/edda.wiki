# Configure AWS Access
 
The two 
You need to set 

```sh
 $ export AWS_ACCESS_KEY_ID=yourAccessKey
 $ export AWS_SECRET_KEY=yourSecretKey
```

'''Note''': You can find your account key and secret key on your AWS accounts [https://portal.aws.amazon.com/gp/aws/securityCredentials Security Credentials] page.

The default PermGen size is too small for Gradle with Scala most of the time
also Edda stores all the AWS resources in memory so it can consume more memory that is typically allocated to Java, so increase the PermGen size and memory limits with this:

```sh
 $ export JAVA_OPTS="-XX:MaxPermSize=256M -Xmx1g"
```

== Build Edda with Gradle ==

```sh
 $ git clone git://github.com/Netflix/edda.git
 Cloning into 'edda'...
 remote: Counting objects: 1740, done.
 remote: Compressing objects: 100% (613/613), done.
 remote: Total 1740 (delta 772), reused 1619 (delta 651)
 Receiving objects: 100% (1740/1740), 358.40 KiB | 274 KiB/s, done.
 Resolving deltas: 100% (772/772), done.
 
 $ cd edda

 $ ./gradlew build
 Download https://github.com/Netflix-Skunkworks/build-repo/raw/master/releases/gradle-release/gradle-release/1.0-SNAPSHOT/gradle-release-1.0-SNAPSHOT.jar
 :compileJava UP-TO-DATE
 :compileScala UP-TO-DATE
 :processResources UP-TO-DATE
 :classes UP-TO-DATE
 :jar UP-TO-DATE
 :javadoc UP-TO-DATE
 :javadocJar UP-TO-DATE
 :scaladoc UP-TO-DATE
 :scaladocJar UP-TO-DATE
 :sourcesJar UP-TO-DATE
 :war UP-TO-DATE
 :signArchives SKIPPED
 :assemble UP-TO-DATE
 :licenseMain UP-TO-DATE
 :licenseTest UP-TO-DATE
 :compileTestJava UP-TO-DATE
 :compileTestScala
 :processTestResources
 :testClasses
 :test
 :check
 :build
 
 BUILD SUCCESSFUL
 
 Total time: 58.437 secs
```
== Download and Start MongoDB ==

Pick Your MongoDB Distribution

* OSX 64bit: <code>http://fastdl.mongodb.org/osx/mongodb-osx-x86_64-2.2.1.tgz</code>
* Linux 32bit: <code>http://fastdl.mongodb.org/linux/mongodb-linux-i686-2.2.1.tgz</code>
* Linux 64bit: <code>http://fastdl.mongodb.org/linux/mongodb-linux-x86_64-2.2.1.tgz</code>
* Solaris 64bit: <code>http://fastdl.mongodb.org/sunos5/mongodb-sunos5-x86_64-2.2.1.tgz</code>

The following examples will demonstrate installing and running on a Mac OSX system, however the instructions should hold for other Unix systems.  Windows should work, but the utilities will be different.

```sh
; Download MongoDB
The distribution for OSX is about 60M.
 $ curl http://fastdl.mongodb.org/osx/mongodb-osx-x86_64-2.2.1.tgz > mongodb.tgz

; Extract MongoDB

 $ tar xzf mongodb.tgz
 
; Start MongoDB

 $ mkdir ./mongo-data
 $ nohup mongodb-*/bin/mongod --dbpath=./mongo-data >mongod.log 2>&1 &
```
== Configure Edda ==

The defaults should work for most simple cases.  If your primary AWS region is not '''us-east-1''' then you will need to change the '''edda.regions''' properties in the configuration file:
```sh
 $ vi ./src/main/resources/edda.properties
```
'''Note''' to understand the various configuration options please read the [[Configuration]] page.

== Start Edda with Gradle ==
```sh
 $ ./gradlew jettyRun
 ...
```
You should see Edda Start up and start processing all the resources under your AWS account for the region you specified.  The output will be pretty verbose, it will log for each new record it sees, each record that is no longer active, and it will log unified diff output for all changes that are detected.  The first time Edda is run it can take several minutes to insert all of the AWS resources into MongoDB, depending on how many resources you have.

In a different shell you can start playing with the [[REST]] APIs on your running Edda server.  Gradle starts a Jetty server on http://localhost:8080 and uses a server root of /edda for this application.  

Find out how many instances you have:
```sh
 $ export EDDA=http://localhost:8080/edda/api/v2
 
 $ curl $EDDA/view/instances
 ["i-0123456789","i-012345678a","i-012345678b",...]
```
Make the output easier to read with the pretty-printer:
```sh
 $ curl "$EDDA/view/instances;_pp"
 [
   "i-0123456789",
   "i-012345678a",
   "i-012345678b",
   ...
 ]
```
Find an instance with a known publicIpAddress:
```sh
 $ curl "$EDDA/view/instances;publicIpAddress=1.2.3.4"
 ["i-012345678a"]
```
See the details of that instance:
```sh
 $ curl "$EDDA/view/instances/i-012345678a;_pp"
 {
   "amiLaunchIndex": 0,
   "architecture": "x86_64",
   "blockDeviceMappings": [],
   "clientToken": "",
   "imageId": "ami-0123456789",
   "instanceId": "i-012345678a",
   "instanceLifecycle": null,
   "instanceType": "m1.xlarge",
   "kernelId": "aki-0123456789",
   "keyName": "keypair",
   "launchTime": 1276882740000,
   "license": null,
   "monitoring": {
     "state": "enabled"
   },
   "placement": {
     "availabilityZone": "us-east-1a",
     "groupName": "",
     "tenancy": "default"
   },
   "platform": null,
   "privateDnsName": "domU-AA-BB-CC-DD-EE-FF.compute-1.internal",
   "privateIpAddress": "10.10.10.1",
   "productCodes": [],
   "publicDnsName": "ec2-1-2-3-4.compute-1.amazonaws.com",
   "publicIpAddress": "1.2.3.4",
   "ramdiskId": "ari-0123456789",
   "rootDeviceName": null,
   "rootDeviceType": "instance-store",
   "securityGroups": [{
     "groupId": "sg-0123456789",
     "groupName": "corp"
   }],
   "sourceDestCheck": null,
   "spotInstanceRequestId": null,
   "state": {
     "code": 16,
     "name": "running"
   },
   "stateReason": null,
   "stateTransitionReason": "",
   "subnetId": null,
   "tags": [],
   "virtualizationType": "paravirtual",
   "vpcId": null
 }
```
Use Field Selectors to pull out the instance state and privateIpAddress:
```sh
 $ curl "$EDDA/view/instances/i-012345678a;_pp:(state:(name),privateIpAddress)"
 {
    "privateIpAddress": "10.10.10.1",
    "state": {
      "name": "running"
    }
 }
```
== Further Reading ==

* Continue experimenting with the APIs and matrix arguments documented in [[REST|here]].
* Configuration options can be found [[Configuration|here]]