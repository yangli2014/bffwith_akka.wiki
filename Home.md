# Welcome to the Backend For the Frontend (BFF) comparison wiki!
This is a single project to compare the performance of BFFs implemented with Akka HTTP (server/client) and with Spring Webflux/WebClient
## Environment setup
We create a simple Spring Boot Webflux application as an API server with User and Role data models. When the application starts, it will generate 50 K data stored in the memory cache. The application support listing all users, getting users by user id, and creating new users.
Two BFF versions were implemented:
* BFF with Akka HTTP: Akka HTTP is built on Akka actor and Akka stream and is known as a high-performance Java development tool.
* BFF with Spring WebFlux: it is known as Spring Web reactive as well know web framework also provides WebClient as reactive HTTP client 

![Screen Shot 2022-09-15 at 4 26 11 PM](https://user-images.githubusercontent.com/9009178/190502853-3bc928cb-95c6-42b1-b721-eebb495059d8.png)
## Test Method:
During the test, the API server and BFF have been tested were running from Intellij IDEA on MacBook Pro with M1 Pro Processor and 32 G RAM. Then use JMeter 5.5 to collect the data and get the metrics

## Test Result:



