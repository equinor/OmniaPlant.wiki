# Streaming to Omnia Timeseries

There are two approaches to write timeseries data to the Omnia Plant Data Platform:

1) Using the Omnia Timeseries API and write data using HTTPS POST with async = true or async = false. This is described more in details here: https://github.com/equinor/OmniaPlant/wiki/Timeseries-Data#writing-timeseries-data

2) Streaming data to a message broker using IoT protocols. 

This documentation will describe point number 2.

## Omnia Timeseries API with HTTP POST versus streaming to broker with IoT Protocols

So you have the option to write timeseries data to Omnia Plant Data Platform by using HTTPS or IoT protocols such as AMQP 1.0. What shall you use? It is difficult to give a final recommendation, but in general:

* HTTP is well known and widely used by all developers, and is highly supported in all programming languages.
* AMQP 1.0 connections are metered as brokered connections and are more appropriate in scenarios with frequent higher message volumes and lower latency requirements, as they provide a persistent messaging channel.
* HTTP and HTTPS are always open on most enterprise firewalls, to gain the same benefit with AMQP we recommend binding it over Secure WebSockets and using port 443.

## Message broker

Omnia Plant Data Platform is using a log-based message broker meaning a publisher sends a message by appending to the end of the log, and a consumer receives messages by reading the log sequentially. Several consumers can independently read the log without affecting each other. 

## Protocols supported

### AMQP 1.0

Omnia Plant Data Platform currently only supports AMQP (Advanced Messaging Queuing Protocol) 1.0 for streaming. AMQP is an open standard and has achieved formal approval as an international standard as ISO/IEC 19494 (https://www.oasis-open.org/).

The message broker requires TLS at all times. The message broker also supports an AMQP Secure WebSockets binding (port 443).

## Client stack

### AMQP

The goal is for any developer using any existing AMQP 1.0 client stack on any platform to be able to interact with the Omnia Plant message broker using AMQP 1.0.

The following client libraries are known to work with the Omnia Plant message broker:

* C#: AMQP .NET Lite (https://github.com/Azure/amqpnetlite)
* Python: Apache Qpid Proton-Python (https://github.com/apache/qpid-proton)
* C: Apache Qpid Proton-Python (https://github.com/apache/qpid-proton)
* Java: Apache Qpid Java Message Service (https://qpid.apache.org/components/jms/index.html)

The client stacks handles the management of AMQP connections, sessions, and links and the handling of frame transfers and flow control, and do not require much if any specific attention from application developers.

## Limitations

* Maximum message size: 1 MB. It is the responsibility of the sender to ensure that the message does not exceed the maximum message size.
* Maximum 20 MB per second / 20 000 messages per second (whichever comes first). The message broker will start throttling when the limitation is hit. How each AMQP library and/or SDK handles this will differ.  

## Authentication & Authorization

The client will be assigned a policy and receive a token (SHA hash) from Omnia Plant team. 

## Prerequisites to stream

### Message schema

The message schema currently supported for streaming timeseries data to the Omnia Plant Data Platform is documented here: https://github.com/equinor/OmniaPlant/tree/master/Omnia%20Streaming/schema

### Metadata

We will only process, store and make valid timeseries available in the Omnia Timeseries API. Valid means that each timeseries object needs to be created in advance with the required metadata using the Omnia Timeseries API. Each object will be assigned a unique id (GUID) that must be included in the message payload. If the payload contains an invalid payload or a payload with an id that don't exist, it will routed to a separate repository.

### Access

When you stream data we will check that you have permissions to write to the timeseries object provided in the payload. If this validation fails, events will be sent to a failure hub assigned to each customer.

## Failure message broker

Messages that don't pass the validation (access, wrong schema, non-existing timeseries etc.) will be taken care of and a message notification consisting of a trace id, timeseries id, status code and message will be sent to a separate failure message broker assigned to each customer. This notification will also contain a link to a storage where the failed data is stored with a retention of 7 days.

## Recommendations

* AMQP requires the establishment of a persistent bidirectional socket in addition to transport level security (TLS) or SSL/TLS. By experience, we don't recommend creating a new socket/connection for each published event, especially if send many events continuously.
* Send messages asynchronously. Sending asynchronously increases the rate at which a client is able to send events.