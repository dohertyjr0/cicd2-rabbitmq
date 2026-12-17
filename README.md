# cicd2-rabbitmq

## Lab 8 — RabbitMQ Exchanges

### Lab 7 summary

In Lab 7, one `orders_queue` was shared by competing workers. RabbitMQ distributed
orders among the workers, so only one worker processed a given delivery.

### Fanout queues

The `lab8.order_events` fanout exchange sends an independent copy to every bound
queue. `lab8.notify` and `lab8.analytics` both received their own copies of the
OrderCreated events.

### Stopping Analytics

When the Analytics listener stopped, `lab8.analytics` kept receiving events into
its Ready count and grew a backlog. The Notification listener continued processing
messages from `lab8.notify`. Restarting Analytics allowed it to process and
acknowledge its backlog.

### Topic routing

`order.*` matches exactly one word after `order`, such as `order.created`.
`order.created.online` does not match `order.*`. `order.#` matches
`order.created.online`, while `payment.#` matches `payment`,
`payment.success`, and `payment.failed.card`.

### Reusable listener

`app/event_listener.py` works with different queues because the queue name is
passed as a command-line argument. RabbitMQ bindings determine which events reach
that queue.

### Poison messages

A poison message repeatedly fails processing, often because the payload is
malformed or the consumer cannot process it. Dead-lettering requires a configured
dead-letter exchange and route so RabbitMQ knows where to send rejected or expired
messages.

### RabbitMQ evidence

- Fanout checkpoint: `lab8.notify` and `lab8.analytics` each received copies of
  OrderCreated events 201 and 202. When Analytics stopped, its Ready count reached
  1 while Notification continued processing.
- Topic checkpoint:
  - `order.created` -> `lab8.orders`
  - `order.cancelled` -> `lab8.orders`
  - `payment.success` -> `lab8.payments`
  - `payment.failed.card` -> `lab8.payments`
  - `order.created.online` -> neither initial queue
  - `payment` -> `lab8.payments`
- Final initial topic counts were `lab8.orders Ready = 2` and
  `lab8.payments Ready = 3`.
- Audit checkpoint: after resetting `lab8.audit`, `order.updated`,
  `payment.failed.card`, and `order.created.online` produced
  `lab8.audit Ready = 3`.

Management screenshots can be saved by the lab user from the Exchanges and
Queues and Streams pages and attached with the Moodle submission.