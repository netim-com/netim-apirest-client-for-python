> [!WARNING]
> **This repository is archived and no longer maintained.**
> This client is not supported anymore and does not follow the current versions of the Netim API. Do not use it for new integrations.
>
> Call the Netim API directly over HTTPS, with the addresses, credentials and examples (cURL, PHP, Python, JavaScript) given in the Netim API documentation. For any question, contact Netim support: https://support.netim.com

# APIRest-client-python

## Description
This client is designed to communicate with the netim REST API.
It can be integrated into all your python projects.

## Configuration
The configuration is done via the conf.xml file where you can specify the API URL, your login, the secret and the language of your choice.
For the login and the secret you can also override them at the instantiation of the object by giving the login and the secret to the constructor

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <url>http://oterest.netim.com/1.0/</url>
    <login>login</login>
    <secret>secret</secret>
    <language>EN</language>
</configuration>
```

## Usage
To communicate with the API, instantiate an APIRest object and use its methods to communicate.

```python
from apirest import APIRest

api = APIRest()

//Exemple
api.hello()

```
By default, the session is closed when the object is destroyed. It is advisable to manually close the session when you no longer need it if you instantiate the object several times, so as not to exceed your session quota.

```python
api = APIRest()

api.hello()

api.sessionClose()

// From here the session is closed. If you want to reuse the session later you will have to do api.sessionOpen();
```