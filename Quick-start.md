## Quick start
You need a **Java EE 7 Server**. This has been tested with:
* Wildfly 10.1.0
* Payara 4.1.2.172
* TomEE Plus 7.0.3
* TODO: Test other

You can also run this on [Kubernetes](/phillip-kruger/notes-example/wiki/Kubernetes) as a Docker image

### Get the code

`git clone https://github.com/phillip-kruger/notes-example.git`

### Compile and deploy to running server
**Wildfly**
```bash
cd notes-example/notes-application
mvn clean install -Pwildfly
```
**or Payara**
```bash
cd notes-example/notes-application
mvn clean install -Ppayara
```
**or TomEE**
```bash
cd notes-example/notes-application
mvn clean install -Ptomee
```

### The application

JSF UI with Bootstrap
* [http://localhost:8080/notes-application](http://localhost:8080/notes-application)

Semantic UI with Javascript connecting to Websocket:
* [http://localhost:8080/notes-application/notes.html](http://localhost:8080/notes-application/notes.html)

Swagger UI that allow access to REST Endpoints:
* [http://localhost:8080/notes-application/api/apiee/](http://localhost:8080/notes-application/api/apiee/)

WSDL that defines the SOAP Endpoints:
* [http://localhost:8080/notes-application/NotesApi?wsdl](http://localhost:8080/notes-application/NotesApi?wsdl)

Log file to see the CDI Events:
* [http://localhost:8080/notes-application/stompee/](http://localhost:8080/notes-application/stompee/index.html)

### Demo
* Start the log file in the [stompee ui](http://localhost:8080/notes-application/stompee/index.html)
* Use the [Swagger UI](http://localhost:8080/notes-application/api/apiee/) to create a note. POST /note/{title}
![screenshot](https://raw.githubusercontent.com/phillip-kruger/notes-example/master/Screenshot_1.png)

This will create a new note, fire a CDI event that will be visible in the log file, and the Semantic UI will update with the note via websockets. The note is persisted to a DB.

* Use the [Swagger UI](http://localhost:8080/notes-applicatione/api/apiee/) to delete the note. DELETE /note/{title}

This will remove the create note and will update the Semantic UI via websockets

