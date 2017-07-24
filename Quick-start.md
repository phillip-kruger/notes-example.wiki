## Quick start
You need a **Java EE 7 Server**. This has been tested with:
* Wildfly 10.1.0
* TODO: Test other

### Get the code

`git clone https://github.com/phillip-kruger/notes-example.git`

### Compile and deploy to running server, example wildfly

`mvn clean install -Pwildfly`

### The application

Semantic UI with Javascript connecting to Websocket:
* [http://localhost:8080/notes-example/notes.html](http://localhost:8080/notes-example/notes.html)

Swagger UI that allow access to REST Endpoints:
* [http://localhost:8080/notes-example/api/apiee/](http://localhost:8080/notes-example/api/apiee/)

Log file to see the CDI Events:
* [http://localhost:8080/notes-example/stompee/](http://localhost:8080/notes-example/stompee/)

### Demo
* Start the log file in the [stompee ui](http://localhost:8080/notes-example/stompee/)
* Use the [Swagger UI](http://localhost:8080/notes-example/api/apiee/) to create a note. POST /note/{title}

This will create a new note, fire a CDI event that should be visible in the log file, and the Semantic UI should update with the note



