# Container Service Gitlab Sample

This wiki contains the getting started content posted to both [Bluemix](https://console.ng.bluemix.net/openwhisk/) and the [Accelerate developer advocacy](https://developer.ibm.com/accelerate/) site.

## Accelerate intro
Containers are a major trend in deploying applications in both public and private clouds. The recent widespread adoption of containers is largely due to the development of standards aimed at making them easier to use, such as the Docker image format and distribution model. One of the key use cases for containers is moving legacy applications to containers which allows for better distribution, scaling and maintenance.

## Accelerate overview
This project shows the power of containers, and how can we move existing applications to cloud. It provides a roadmap for developers who’ve been asked to migrate to Cloud and leverage Cloud-native packaging using containers. We will show how a common multi-component application can be deployed on the Bluemix container service. Each component runs in a separate container or group of containers.

Gitlab represents a typical multi-tier app and each component will have their own container(s). The microservice containers will be for the web tier, the state/job database with Redis and PostgreSQL as the database – clustering with Bluemix container groups. 

## Accelerate flow and diagram

1. User interacts with Gitlab via the web interface or by pushing code to a git repo. This container runs the main Ruby on Rails application behind NGINX and gitlab-workhorse which is a reverse proxy for large HTTP requests like file downloads and git push/pull.

2. Gitlab keeps track of projects, merge requests, groups, etc. in PostgreSQL.

3. Redis acts as a job queue for background tasks.

## Accelerate components
* IBM Container Service
* Redis
* NGINX
* PostgreSQL

## Accelerate technology
* OpenWhisk
* MySQL from Compose

## Accelerate links
* [What makes serverless architectures so attractive?](https://developer.ibm.com/opentech/2016/09/06/what-makes-serverless-attractive/) - Serverless architectures are one of the hottest trends in cloud computing this year, and for good reason. There are several technical capabilities and business factors coming together to make this approach very compelling from both an application development and deployment cost perspective.

* [Build a cloud native app with Apache OpenWhisk](https://developer.ibm.com/tv/build-a-cloud-native-app-with-apache-openwhisk/) - At this live coding event, Daniel Krook provides an overview of serverless architectures, introduces the OpenWhisk programming model, and then deploys an OpenWhisk application on IBM Bluemix, while you watch, step-by-step.

## Accelerate blog post
Autoscale your REST APIs with OpenWhisk

Imagine that your team is a mobile video game studio of three people. You just released an addictive new puzzle game that users can play with friends. People love it. Then Apple features it on the App Store. The social connections overload your backend services. Score data overwhelms your database. The one-star reviews pour in.

But it doesn't have to be this way. If you had implemented your backend logic as individual microservices deployed to a serverless platform like OpenWhisk, the system could have autoscaled to match demand exactly. And you would have paid only for the resources consumed in direct proportion to the number of users that paid for your game.

This is the promise of an event-driven, serverless architecture for new cloud-native applications such as those that support the microservices needed for mobile gaming backends. Check out the new OpenWhisk demo on building Serverless HTTP REST APIs and start dreaming about building your next hit game, not worrying about its backend infrastructure.