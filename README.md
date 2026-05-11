# Module 9 - Software Architecture (Publisher)

1. How much data will the publisher send to the broker in one run?
   Based on main.rs, the publisher sends 5 events to the message broker in one run.It sequentially publishes 5 UserCreatedEventMessage structs for Amir, Budi, Cica, Dira, and Emir.
2. Same url explanation.
   It is the same as the one in the subscriber's program because the publisher and subscriber communicates through the exact same message broker, the one at localhost 5672. The publisher will send the messages to this exact broker, and the subscriber will receive the messages from this exact broker. If the URL was different, the message won't reach the subscriber at all. 

Running RabbitMQ:
![RabbitMQ](assets/images/running-rabbitMQ.png)

Making a connection:
![connection](assets/images/connection-rabbitMQ.png)

Terminal capture:
![terminal](assets/images/terminal.png)

The left window shows the publisher's code build. When it ran, the publisher connects with the message broker (RabbitMQ) and sends the 5 UserCreatedEventMessage events into the queue. After that, the publisher's job is done. The program's exiting is shown in the left terminal, in which it turns back to regular terminal prompt, indicating the publisher is not running anymore.

The right window shows the subscriber which is still running. The subscriber actively listens to the broker. It monitors the user_created in the RabbitMQ queue. As soon as the publisher sends the 5 events to the queue, the subscriber picked them up and processed them one by one. It can be seen in the terminal in which it prints out "In Samuel's ... "2406435830-Amir" ... " and so on until Emir.

------
![cons-ack](assets/images/cons-ack.png)
The spikes shown in the graph indicates the "Consumer Ack" as shown in the RabbitMQ interface. It is also known as consumer acknowledgement, which means the subscriber successfuly receives and processes an event from the queue. When this happens, the subscriber sends an acknowledgement signal back to RabbitMQ, hence the spike in the graph. From the picture above, it shows that it peaked at 3 acknowledgements per second. 