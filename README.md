# PatientBatchLoader

This application was originally generated using JHipster 4.13.0, you can find documentation and help at [http://www.jhipster.tech/documentation-archive/v4.13.0](http://www.jhipster.tech/documentation-archive/v4.13.0). After generation, I stripped out many of the features that were unnecessary for the Spring Batch demo. 

## Dependencies

### Java

This application is built for and runs on JDK 1.8.

### Maven

The project now uses Maven as the build tool (pom.xml). All dependencies have been migrated to Maven equivalents.

### IDE

The project can be built using any IDE (IntelliJ IDEA, Eclipse, etc.).

### Spring Boot

The project leverages Spring Boot version 2.0.0.RELEASE. 

### Spring Batch

The project leverages Spring Batch version 4.0.0.RELEASE.

## Development

To start your application in the dev profile, simply run:

    mvn spring-boot:run

## Testing

To launch your application's tests, run:

    mvn test

## Building for production

To optimize the PatientBatchLoader application for production, run:

    mvn -Pprod clean package

To ensure everything worked, run:

    java -jar target/*.jar

## Configuration

- Dev profile: default (activated by default)
- Prod profile: activated with -Pprod flag
- Environment-specific config: src/main/resources/config/application-{dev,prod}.yml
- Liquibase changelogs: src/main/resources/config/liquibase/changelog/
- Batch jobs disabled by default (spring.batch.job.enabled=false)
- Batch input path: c:/demo/patient-batch-loader/data (configurable via application.batch.inputPath)
- Main class: com.pluralsight.springbatch.patientbatchloader.PatientBatchLoaderApp
