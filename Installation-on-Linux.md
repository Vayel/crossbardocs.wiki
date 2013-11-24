# Self-hosted system
_Please help write this section_.

<!--
# Webhosted system at Webfaction

These are **INCOMPLETE** notes on my installation on a CentOS 6.4 system hosted by Webfaction.
 
1. In Webfaction's Control Panel, creat a custom application that listens on a port assigned by Webfaction. Let's call that assigned port number <port>. Let's call the application <webapp>. Hence a directory ~/webapps/<webapp> gets created for you.
1. I also assume you have created a domain and a website that connects the domain to the application.
1. Navigate to ~/webapps/<webapp> and create a virtual environment (let's assume it's being called <venv>): virtualenv-2.7 <venv>
1. cd <venv>
1. source bin/activate
1. pip install wsaccel
1. pip install ujson
1. pip install crossbar
1. _Pending: Edit the configuration file in <venv>/bin/cbdata/web. Change in particular the port number from 9090 to <port>_

To be continued.
-->