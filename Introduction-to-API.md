****Explain REST and RESTFUL?
REST stands for representational state transfer. That means that the state itself is not transferred but a mere representation of it is. RES is basically an architectural style of development which follows some rules- It should be stateless, It should access all the resources from the server using only URI, It does not have a session, and it uses one and only one protocol - HTTP.

****Mention what are the HTTP methods supported by REST?
 Get, post, put and delete and head.

****Explain the architectural style for creating web API?
 The Web API architecture style is a hybrid style derived from REST, RPC styles( Remote Procedure Call) and SOAP style.

****Explain the RESTFul Web Service?
Restful Web Service is a lightweight, maintainable, and scalable service that is built on the REST architecture. Just like SOAP (Simple Object Access Protocol), which is used to develop web services by the XML method, RESTful web services use web protocol i.e. HTTP protocol method. RESTful web service implementation defines the method of accessing various resources that are required by the client and he has sent the request to the server through the web browser.

****Explain what is a “Resource” in REST?
A resource is an object with a type, associated data, relationships to other resources, and a set of methods that operate on it. It is similar to an object instance in an object-oriented programming language, with the important difference that only a few standard methods are defined for the resource (corresponding to the standard HTTP GET, POST, PUT and DELETE methods). 

****Which protocol is used by RESTful web services?
 HTTP

****What is messaging in RESTful web services?
RESTful Web Services make use of HTTP protocols as a medium of communication between client and server. A client sends a message in the form of an HTTP Request and the server responds in the form of an HTTP Response. This technique is termed as Messaging. These messages contain message data and metadata i.e. information about the message itself.

****State the core components of an HTTP Request?
Verb: Includes methods like GET, PUT, POST, etc., Uniform Resource Identifier for identifying the resources available on the server. HTTP Version for specifying the HTTP version. HTTP Request header contains metadata for the HTTP Request message as key-value pairs. For example, client ( or browser) type, format supported by client, the format of the message body. HTTP Request body that contains the representation of the resources or Message content in use.

****State the core components of an HTTP response?
Request Code: This contains various codes which determine the status of the server response.
HTTP Version for specifying the HTTP version. HTTP Response header for containing the information about the data. HTTP Response body that contains the representation of the resources in use.

****What do you understand about payload in RESTFul web service?
payload refers to JSON-formatted text that is either posted (via an HTTP POST) to a web service when a user creates a resource or returned from a web service (via an HTTP GET) when a user requests a resource (or resources).

****Explain the caching mechanism?
 When a caching mechanism is in place, it helps improve delivery speed by storing a copy of the asset you requested and later accessing the cached copy instead of the original.

****List the main differences between SOAP and REST?
The main difference b/w SOAP and REST is that SOAP has high security, less flexibility, more complexity and low performance. However, in REST, it supports better performance, more flexibility, more performance but less security.

****Enlist advantages and disadvantages of ‘Statelessness’.
 Advantage of stateless applications is that the maintaining parties don't have the responsibility of managing the resident memory. Stateless applications can be less costly than a similar stateful application. They can also be less complex, as there’s no requirement to take in data and keep it on hand, to record it for use later. Every session is brand new and the same programming occurs.
There are some disadvantages too and these are- they will not keep information about a particular user session. This issue is evident in the design of cookies to handle user session information on the internet. 
