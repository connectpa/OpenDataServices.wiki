The service to populate the data and its metadata as Odata standard.
## Execution
To build the project and its test it is enough to run, from `ODataService` directory:
```
$ mvn clean install
```
On the other hand, to run and deploy the project:
```
$ mvn clean spring-boot:run
```
Once started, the log files are available in the local `target/logs` directory.

After building and deploying the service to the server, you can try the following URLs for:
* Service Document http://localhost:8080/odata
* Metadata Document http://localhost:8080/odata/$metadata
* Read Entity Collection http://localhost:8080/odata/Product_Set
* Read a Single Entity http://localhost:8080/odata/Product_Set(1)
* Read a Property for a Single Entity http://localhost:8080/odata/Product_Set(1)/DESCRIPTION
* System Query Options ...
