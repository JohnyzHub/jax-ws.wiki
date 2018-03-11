Procedure for RPC based webservice: (Web based application):
	
Server: 
1) Create a web based maven application using archetypeArtifiactId=maven-archetype-webapp
2) Annotate the webservice class with 
@Webservice and @SOAPBinding(style=Document)
3) Build the maven application and deploy it to an application server.
4) Access the url: 
localhost:<portnumber>\<artifactId>\<servicename>?wsdl

Client:
1) Create a standalone maven application
using archetypeArtifactId=maven-archetype-quickstart
2) From the command prompt create service stub classes
wsimport -keep localhost:<portnumber>\<artifactId>\<servicename>?wsdl
3) Place the generated service classes in a package under src folder.
4) Create a client class to acces the service operation methods
ServiceClass.portName.opeationName()
