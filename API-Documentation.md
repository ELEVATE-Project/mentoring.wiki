
### What is API documentation?

API documentation will consist of requests and sample responses of each API and postman collection of particular services. This API documentation can be seen by visiting the respective services link.


### Postman Collection 

Postman collection can be found inside src/api-doc, directly imported to the postman collection. It will also consist of env variables collection, which will be used across multiple API services.

### How to generate API documentation files?

To generate API documentation files we need an API specification file in YAML format it should be in the api-doc folder. For generating API docs we have used the redoc library.

## Command to generate API documentation

`redoc-cli build -o ./api-doc/index.html ./api-doc/api-doc.yaml`

### API Documentation Links

Mentoring: https://dev.elevate-apis.shikshalokam.org/mentoring/api-doc

Users: https://dev.elevate-apis.shikshalokam.org/user/api-doc

Notification: https://dev.elevate-apis.shikshalokam.org/notification/api-doc

