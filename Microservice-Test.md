### Unit Test

### End-to-end Test

### Test Coverage

Define properties for SonarQube & JaCoCo in the CI/CD property file or pom.xml:
```
<properties>
  <jacoco.version>0.8.7</jacoco.version>
  <sonar.version>3.9.0</sonar.version>
  <sonar.java.coveragePlugin>jacoco</sonar.java.cooveragePlugin>
  <sonar.jacoco.reportPath>${project.basedir}/../target/jacoco.exec</sonar.jacoco.reportPath>
  ...
</properties>
```
