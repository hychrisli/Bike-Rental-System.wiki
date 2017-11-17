Our Spring Pubsub Integration is inspired by post https://spring.io/guides/gs/messaging-gcp-pubsub/

## pubsub

* /pubsub directory keeps shared resources
* Topics and Subscriptions of the whole project should be specified in package cmpe282.pubsub.Topics and package cmpe282.pubsub.Subscriptions respectively;
* Sub-projects(services), such as Station should refer to the topics and subscriptions in /pubsub
```xml		
		<dependency>
			<groupId>cmpe282</groupId>
			<artifactId>pubsub</artifactId>
			<version>0.0.1-SNAPSHOT</version>
		</dependency>
```
* Messages are represented as POJOs in services (see cmpe282.pubsub.msg.HelloStation). We use jackson.databind.ObjectMapper to convert between POJO and JSON. The corresponding JSON strings are transferred through pubsub among services
* cmpe282.pubsub.example.PublisherExample shows how to create publisher using GCP client libraries
* cmpe282.pubsub.example.SubscriberExample shows how to create subscriber using GCP client libraries

## Station Example
* /station directory is used for service station
* Please read https://spring.io/guides/gs/messaging-gcp-pubsub/ for more information
* cmpe282.station.inbound package includes all subscribers of station service
* cmpe282.station.outbound package includes all publishers
* cmpe282.station.msghandler package includes handlers to process receive the message


