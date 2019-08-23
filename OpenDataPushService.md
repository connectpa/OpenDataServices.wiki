The service to push OpenData datasets and the real data. 
## Execution
To build the project and its test it is enough to run, from `OpenDataPushService` dierectory:
```
$ mvn clean install
```
On the other hand, to run and deploy the project:
```
$ mvn -Pdebug
```
Once started, the log files are available in the local `target/logs` directory.

The REST API documentation is available at http://localhost:8080/swagger-ui.html