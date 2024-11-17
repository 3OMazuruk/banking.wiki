## Before You Start

## Get the Source Code
```
git clone https://github.com/3OMazuruk/banking.git
cd banking
sh ./config.sh
```

## Build from the Command Line
### Development
To start your application in the dev profile, run:

```
./mvnw
```
### Building for production
#### Packaging as jar

To build the final jar and optimize the banking_3om application for production, run:

```
./mvnw -Pprod clean verify
```

To ensure everything works, run:

```
java -jar target/*.jar
```
### Packaging as war

To package your application as a war in order to deploy it to an application server, run:

```
./mvnw -Pprod,war clean verify
```

### Testing
To launch your application's tests, run:

```
./mvnw verify
```
### Code quality

Sonar is used to analyze code quality. You can start a local Sonar server (accessible on http://localhost:9001) with:
```
docker-compose -f /docker/sonar.yml up -d
```
Then, run a Sonar analysis:

```
./mvnw -Pprod clean verify sonar:sonar
```

## Install in the local Maven repository
To install the final jar and optimize the banking_3om application for production in local Maven repository, run:

```
./mvnw -Pprod clean install
```