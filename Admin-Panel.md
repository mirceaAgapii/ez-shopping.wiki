<img src="img/logo-spring-boot-admin.png">

For better administration of the server application a Spring Boot Admin application was created. This application
 provides the following features:

* Show health status
* Show details, like
* JVM & memory metrics
* micrometer.io metrics
* Datasource metrics
* Cache metrics
* Show build-info number
* Follow and download logfile
* View jvm system- & environment-properties
* View Spring Boot Configuration Properties
* Support for Spring Cloud's postable /env- &/refresh-endpoint
* Easy loglevel management
* Interact with JMX-beans
* View thread dump
* View http-traces
* View auditevents
* View http-endpoints
* View scheduled tasks
* View and delete active sessions (using spring-session)
* View Flyway / Liquibase database migrations
* Download heapdump
* Notification on status change (via e-mail, Slack, Hipchat, ...)
* Event journal of status changes (non persistent)

### Frontend Admin page
<img src="img/admin.png">
Also, an admin page was created in the web interface that can be used for monitoring:
*  some server statuses
*  the number of HTTP requests divided into 4 groups: 200, 400, 404 and 500
*  also an HTTP trace with data about each HTTP request
*  administrator also has the possibility to make any manipulations with entities like users, products, stores, etc.
<img src="img/admin_users.png">