Last update: December, 2016.

### Major functionalities:
- [x] Fix the MARS Client library (JWT changes)
- [ ] Refactor the MARS Client library (separate core from components)
- [ ] Move Token handling to a plugin
- [x] Deploy server as a Windows service
- [ ] Improve error management (server side)
- [x] Improve error management (client side)
- [x] Enable parallel requests from client library
- [x] Readers (automatic deserialization from http request body and parameters)
- [x] Deploy server as Apache module
- [x] Deploy server as IIS ISAPI module 
- [ ] Implement a session persistence mechanism (server-side)
- [ ] Proxy emitted by the server (JS and Delphi)
- [ ] Cache mechanisms support

### Minor functionalities:
- [x] Parameters JSON persistence
- [x] Enable emission of API schema and information
- [ ] Provide an example of high scability (multiple application servers, possibly with a session persistence server node)
- [ ] Fix the static webserver extension

Aside of these functionalities, I will add unit and integration testing (refactoring code where needed).