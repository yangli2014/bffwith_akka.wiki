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
* BFF implemented with Akka HTTP: both the API server and BFF were running from Intellij without any VM parameters
![bff_akka](https://user-images.githubusercontent.com/9009178/190507387-e660102e-0a29-4ced-a33c-e0a24360000c.png)
* BFF implemented with Spring boot web flux: I have to add ```-Xms1g -Xmx4g``` as VM parameters to the Java application config in the Intellij otherwise during the test the server will get an OOM error.

![bff_spring](https://user-images.githubusercontent.com/9009178/190508513-de585997-e5ad-4249-9b4d-7872ebdc98c9.png)

When I tried to increase the throughput, the HTTP request error rate increased.

![bff_spring_error](https://user-images.githubusercontent.com/9009178/190508693-0ff2e888-7537-464f-9773-469a4f756a3d.png)

## Conclusion:
* Although the Akka HTTP version of the BFF has a little bit better performance on the response time, it has much better throughput compared to the Spring boot web flux version.
* The Akka HTTP version also has much better back pressure management to reduce the stress on itself and the backend REST API server.  


