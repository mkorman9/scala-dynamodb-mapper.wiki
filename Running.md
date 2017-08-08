To play with the framework you have to either run standalone DynamoDB process, or use SaaS version available on AWS. The first option is recommended to start with.

Most recent standalone DynamoDB can be downloaded from [HERE](https://s3-us-west-2.amazonaws.com/dynamodb-local/dynamodb_local_latest.tar.gz). In order to start it, you have to unpack it and execute the following command in directory containing unpacked jar:
```
java -jar DynamoDBLocal.jar -inMemory
```
In order to clean saved data, just terminate the process and execute it once more.