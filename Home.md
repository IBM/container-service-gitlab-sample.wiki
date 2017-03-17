# Container Service Gitlab Sample

This wiki contains the getting started content posted to both [Bluemix](https://console.ng.bluemix.net/openwhisk/) and the [Accelerate developer advocacy](https://developer.ibm.com/accelerate/) site.

## Accelerate intro
Containers are a major trend in deploying applications in both public and private clouds. The recent widespread adoption of containers is largely due to the development of standards aimed at making them easier to use, such as the Docker image format and distribution model. One of the key use cases for containers is moving legacy applications to containers which allows for better distribution, scaling and maintenance.

## Accelerate overview
This project shows the power of containers, and how can we move existing applications to cloud. It provides a roadmap for developers who’ve been asked to migrate to Cloud and leverage Cloud-native packaging using containers. We will show how a common multi-component application can be deployed on the Bluemix container service. Each component runs in a separate container or group of containers.

Gitlab represents a typical multi-tier app and each component will have their own container(s). The microservice containers will be for the web tier, the state/job database with Redis and PostgreSQL as the database.

## Accelerate flow and diagram

![](https://github.com/IBM/container-service-gitlab-sample/blob/master/images/gitlab_container.png)

1. User interacts with Gitlab via the web interface or by pushing code to a git repo. Gitlab container runs the main Ruby on Rails application behind NGINX and gitlab-workhorse which is a reverse proxy for large HTTP requests like file downloads and git push/pull. When serving repositories over HTTP/HTTPS GitLab utilizes the GitLab API to resolve authorization and access as well as serving git objects.

2. After authentication and authorization, Gitlab Rails application puts the incoming jobs, job information, meta data on Redis job queue which acts as non-persistent database 

3. Repositories are created in local file system 

4. User created users,roles, merge requests, groups, etc. are stored in PostgreSQL.

5. User accesses repository going through git shell.

## Accelerate components
* IBM Container Service
* Gitlab
* Redis
* NGINX
* PostgreSQL

## Accelerate technology
* Bluemix Container Service

## Accelerate links
* [Auto-scaling for IBM Containers](https://www.ibm.com/blogs/bluemix/2016/06/auto-scaling-ibm-containers-2/) - Auto-scaling empowers businesses to assure clients with a fluid experience and cost optimization.

* [Tutorials and other resources for learning about IBM Bluemix Container Service](https://console.ng.bluemix.net/docs/containers/container_tutorials.html) - As a supplement to the IBM® Bluemix® Container Service documentation, try out these tutorials and other resources.

## Accelerate blog post
