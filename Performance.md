##Single recipient transfer
Being a Service Bus, Zebus won't achieve the same speed as raw async sockets, but it still manages to send more than 140K messages per second between two desktop machines.

##Multiple recipients transfer
Sending a message to multiple Peers takes longer than simply sending it to one, but it shouldn't slow things down too much.
The following chart shows the evolution of the average reception speed as the number of recipients grows.

![Distributed performance tests results](./content/distributed_performance.png)

##Routing performance
