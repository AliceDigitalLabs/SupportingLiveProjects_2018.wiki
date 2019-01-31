Remember the [Urban Wild](https://github.com/TheUrbanWild/WildLogging)? We relied on a PaaS called Restlet to provide us with a REST server. Now we want to use a different provider. This [article and project](https://github.com/aliceliveprojects/WildLoggingDBParent) shows you how we implemented a Postgres-backed web-service with the same REST-interface, so we could simply point the Urban Wild single page web app at that, instead.
This article will take you through
* RESTful APIs
* Swagger Code generation tools
* NodeJS server
* Heroku compute provider 
* Remote Postgres Databases
* Implementing RESTful API with SQL