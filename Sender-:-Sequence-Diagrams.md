Following the Sequence Diagrams for the sending operation by AMQP sender clients.

## Sender : settled mode

In that case the AMQP sender specifies the `snd-settle-mode` as `settled` so it sends every message with the settled flag to true. The source bridge endpoint sends the message itself to the Apache Kafka server and it doesn't care any feedback from it. We can consider it an AT MOST ONCE delivery.

[[sender_settled.png]]

## Sender : unsettled mode

In that case the AMQP sender specifies the `snd-settle-mode` as `unsettled` so it sends every message with settled flag to false. The source bridge endpoint sends the message to the Apache Kafka server and then it waits for an acknowledgment in order to send a disposition with info on message settled and the related delivery status (ACCEPTED or REJECTED).

[[sender_unsettled.png]]

## Sender : mixed mode

In that case the AMQP sender specifies the `snd-settle-mode` as `mixed` so it can mix the above behavior for each single message.