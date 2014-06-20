* [Add chat to existing Web app](#add-chat-to-existing-web-app)

## Polyglot application components

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_5.png)

## Serving browser, hybrid and native mobile frontends

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_3.png)

## Create JavaScript-only Web app

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_2.png)

## Add chat to existing Web app

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_4.png)

## Add real-time to existing Web app

Another scenario is when you have an existing, classical Web application to which you just want to *add* some real-time features without rewriting the app.

Crossbar.io features a [*HTTP Pusher* service](https://github.com/crossbario/crossbar/wiki/Application-Scenarios) which allows to inject WAMP real-time events using plain old HTTP/POSTs:

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_1.png)

The *HTTP Pusher* service of Crossbar.io **can be used from any Web application framework that is able to do (outgoing) HTTP/POST requests**. It does not matter whether the framework is asynchronous, threaded, blocking or something else, as long as it can trigger HTTP/POSTs.

Which means, it'll work from e.g.

* [Django](https://www.djangoproject.com/), [Flask](http://flask.pocoo.org/), [CherryPy](http://www.cherrypy.org/) or any other [WSGI](http://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) based framework
* [PHP](http://www.php.net/)
* [Rails](http://rubyonrails.org/)
* [ASP.NET](http://www.asp.net/)
* Java [Servlet](http://en.wikipedia.org/wiki/Servlets), [JSP](http://en.wikipedia.org/wiki/JavaServer_Pages), [JSF](http://en.wikipedia.org/wiki/JavaServer_Faces), [Apache Struts](http://en.wikipedia.org/wiki/Apache_Struts_2), ..

For further information, please consult [*HTTP Pusher* service](https://github.com/crossbario/crossbar/wiki/Application-Scenarios).

_____________

<br><br>

## Serving static Web and CGI

![Crossbar.io Node](https://github.com/crossbario/crossbar/raw/master/docs/figures/gen/crossbar_application_scenario_6.png)


