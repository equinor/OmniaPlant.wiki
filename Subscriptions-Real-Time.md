The subscriptions realtime API is an extension of the general subscriptions API. It allows customers to create temporary real-time streams of IMS timeseries data to an event hub of their choosing. 

Before streaming can commence the customer must first use the realtime/destination endpoint to register their Event Hub connection string. This connection string must contain a write policy which will permit the real-time routing function to write the data points to this hub.

Then customers can create subscriptions to IMS timeseries, with a given lifetime. The default lifetime for a stream is set to 10 m. The maximum allowed lifetime is 35 d. For the duration of the stream, data will be delivered in real-time to the customer hub. Real-time in this context is: as soon as the data is written to the IMS, it will be routed to the customer hub. Delays between the sensors and the IMS can occur. 

Customers will need a Subscriptions.Write permissions. Create real-time subscriptions.