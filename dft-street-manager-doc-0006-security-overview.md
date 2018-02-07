# Security overview

###### Author(s) - Alistair Cowan, Phil Allen, Steven Alexander

### Data flow

TODO data flow diagram Steven/Ali/Phil

### Authentication and authorisation

TODO diagram Steven/Ali/Phil

TODO Registration Phil

TODO critical national infrastructure Phil

### Connection between components

TODO Steven/Phil

### Database user access

Each component which accesses a database should do so with specific user credentials with permissions set following the [principle of least privilege](https://www.owasp.org/index.php/Least_privilege). Database changes/migrations should be performed using separate credentials as part of the deployment process, so not exposed in the running application.

### Common types of attacks

The system should have prevention/countermeasures for attacks described in the [OWASP top 10](https://www.owasp.org/index.php/Top_10-2017_Top_10).

TODO list specific countermeasures: Steven

1. *A1:2017-Injection* - Basic request sanitisation of invalid characters will be performed on all inbound requests (e.g. using [express-sanitized](https://www.npmjs.com/package/express-sanitized)) and use of `eval(...)` will be prevented via linting. All SQL calls will be wrapped using [Knex](http://knexjs.org/) to prevent SQL injection.
2. *A2:2017-Broken Authentication* - 
3. *A3:2017-Sensitive Data Exposure* - 
4. *A4:2017-XML External Entities (XXE)* - 
5. *A5:2017-Broken Access Control* - 
6. *A6:2017-Security Misconfiguration* - 
7. *A7:2017-Cross-Site Scripting (XSS)* - 
8. *A8:2017-Insecure Deserialization* - 
9. *A9:2017-Using Components with Known Vulnerabilities* - 
10. *A10:2017-Insufficient Logging & Monitoring* -  See [Monitoring and Logging details](dft-street-manager-doc-0002-solution-architecture#monitoring-and-logging).
