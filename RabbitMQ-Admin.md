## RabbitMQ Admin

### Resetting rabbit

To wipe RabbitMQ state:

sudo rabbitmqctl reset *or* sudo rabbitmqctl force_reset

Note, you cant do this while it is running. DO NOT do something like "sudo invoke-rc.d rabbitmq-server stop" - Rather, do "sudo rabbitmqctl stop_app" and "sudo rabbitmqctl start_app" after resetting.

You can confirm it worked by doing something like "sudo rabbitmqctl -n rabbit@tclpc02 list_queues"