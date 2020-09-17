Welcome to the dynamoplus wiki.

Dynamoplus is a serverless back-end written in python based on dynamodb. 

The goal is to provide REST APIs to easily access to dynamodb and to hide the "GSI overloading" implementation([for further details](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-gsi-overloading.html)). 

### Main features

- create collections 
- store documents in a collection (CRUD API)
- limit the access to your collections only to given clients
- define access patterns to query documents