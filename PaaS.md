## Azure Web PubSub

* What is the service?

`
Azure web pubsub service provides web socket connections for the real time communication. Web socket connections are duplex connections where both client and server can initiate the requests, e.g. chat application. This is good for the usage as general websocket service unlike SignalR which is mostly used for .Net based application due to the presence of native signalR libraries.
`

* How it's different from http service?

`
http works on request -> response model and for each request new connection needs to be established (Too many connections need to be established for real time chat application) & only client can initiate the request unlike web pubsub.
`

* How it works?

`You create the pubsub service in azure` <br>
`Write a code to subscribe the content from the pubsub service (You can send back the message too)->Replace the connection string.` <br>
`Write a code to publish the content on pubsub service ->Replace the connection string.` <br>
`Try running the subscribe and then publish code and you should be able to receive the content to and fro.` <br>


* Use cases?

`Chat applications`<br>
`IoT applications`<br>
`Real time broadcasting`<br>
`Stock market app & data streaming`<br>

* High availability?

`
Web pubsub is a regional service however this can be replicated to other regions in premium version.
`

* How Backup is managed?

`
Since it's a PaaS service, it can be recreated with the same name if deleted. However, connection string needs to be replaced in application.
`

* How to check the logs?

`Diagnostics settings can be enabled to send the logs to LAW ` <br>
`You can use Live trace tool to see the messages received and troubleshoot`

* Monitoring?

`
You can use Live trace tool to see the messages received and troubleshoot
You can use metric charts
`

* Cost?

`Need to check`

* Factors responsible for increasing the cost?

`Scale Units`

* Limitations 

`It's a regional service`<br>
`No guarantee of delivery of message`

* Alternatives

`SignalR Azure service`<br>
`Alby`<br>
`Pusher`<br>
`Socket.IO`<br>

* Link of github project tutorial

`
`









































































