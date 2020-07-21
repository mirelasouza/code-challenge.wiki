* Regarding the infrastructure on our cloud that will receive all this data, we are really delayed, and it is exactly where we need your help, to help us answering these questions: How are we going to receive all the location data from the couriers' app? What protocols, services, components we are going to use to proper receive the data, store it and be available to be used in other products. 

Answear
#### Is very important to create some components inside AWS to handle ‘moved’ data as location for each order requested. If need to handle datas that are changing and these infos are needed to design the business model effectively it will be necessary take a look to those component offered by AWS. For sensitive data as in architecture Pub/Sub AWS offers the SNS (Simple Notification Service) and SQS (Simple Queue Service) that works properly with messages without losing any info and still ensuring the quality no need a 3rd part system.

* Should we create an API for it?
#### It is necessary to create a stable communication between the endpoints and an API can perform this job properly. API Gateway of AWS works fine with lambda functions

* Should we use some specific managed component to receive this information?
#### To manager the informations the SNS service is the most recommended because it deliver trusted information and durable, auto scale large payload and provide a durable storage of messages. 

* Should we use queues, pub-sub mechanisms, serverless components? 
#### To achieve the objective of delivery with quality and reliability, the SQS ‘organizes’ the messages flow coordinated by SNS mechanism to deliver message for endpoints once requested. The Lambda will enable or activate services once requested performing operational activities. 

* While receiving this location data associated with order's information, imagine we need to ingest more information to it.
How would we do this?
#### You can create new queue(s) to store messages, to group tasks and store notification. So every time you receive a new message, or updates. 

* In which layer that you have proposed in the previous answer? 
#### responder...

* We need to create an API to retrieve the last retrieved location from an order.
How do you propose us to do this?
#### create an API Gateway to communicate with a queue SQS

* While receiving location data, can you elaborate a solution to store the order's last location information?
#### DynamoDB is a good options to store the register once the database offers high availability and quality. 

* If we need to notify the users about each order's status, how would you implement this while collecting the data? 
#### lambda function listening or location update event and giving push push to the user.

* How to store the data and how to make it available to be queried by our Data Analytics team? 
#### By the API Gateway you can create a lambda function to receive the datas and store into DynamoDB. It’s an easy and performatic way to handle. Dynamo offers high availability and quality.  