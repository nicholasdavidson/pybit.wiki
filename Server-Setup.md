To configure the pybit-web application:

* Double check that any dependencies are installed.
* Make sure you have the hostnames and credentials of the RabbitMQ and PostreSQL servers to hand.
* Edit configs/web.conf to use the appropriate values.
* If you want to use mod_wsgi to serve pages using apache, then modify the sample apache_config.txt with the appropriate values, and configure the virtual host. Also, make sure you have "WSGIPassAuthorization On", or basic auth wont work.