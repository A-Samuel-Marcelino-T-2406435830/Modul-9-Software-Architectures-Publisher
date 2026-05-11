# Module 9 - Software Architecture (Publisher)

1. How much data will the publisher send to the broker in one run?
   Based on main.rs, the publisher sends 5 events to the message broker in one run.It sequentially publishes 5 UserCreatedEventMessage structs for Amir, Budi, Cica, Dira, and Emir.
2. Same url explanation.
   It is the same as the one in the subscriber's program because the publisher and subscriber communicates through the exact same message broker, the one at localhost 5672. The publisher will send the messages to this exact broker, and the subscriber will receive the messages from this exact broker. If the URL was different, the message won't reach the subscriber at all. 

Running RabbitMQ:
![RabbitMQ](assets/images/running-rabbitMQ.png)

