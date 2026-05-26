# PatientBatchLoader Agent Guidelines

## Development Commands
- Start dev app: `mvn spring-boot:run`
- Run tests: `mvn test`
- Production build: `mvn -Pprod clean package`
- Run production: `java -jar target/*.jar`

## Key Technical Details
- Java 8 required
- Spring Boot 2.0.0.RELEASE
- Spring Batch 4.0.0.RELEASE
- Main class: `com.pluralsight.springbatch.patientbatchloader.PatientBatchLoaderApp`
- Batch jobs disabled by default (spring.batch.job.enabled=false)
- Batch input path: c:/demo/patient-batch-loader/data (configurable via application.batch.inputPath)

## Profiles & Configuration
- Dev profile: default (activated by default)
- Prod profile: activated with -Pprod flag
- Environment-specific config: src/main/resources/config/application-{dev,prod}.yml
- Liquibase changelogs in src/main/resources/config/liquibase/changelog/

## Testing Notes
- Uses Spring Batch Test (org.springframework.batch:spring-batch-test)
- Test resources in src/test/resources

## Migration Notes
- Gradle files (build.gradle, settings.gradle, gradlew, gradlew.bat, gradle/*) are no longer used
- Maven is now the build tool (pom.xml)
- Java 8 is still required
- All dependencies have been migrated to Maven equivalents