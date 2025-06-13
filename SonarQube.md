### Overview

It is a tool performing static code analysis.

### Exclude Coverage

Use sonar.exclusions


### Exclude Violations

Use //NOSONAR at the end of the line
-Do not use it unless you really disagree with SonarQube reports and add reasons after it.

Use @SuppressWarnings("rule-identifier")
- get the rule identifier from the violation link in SonarQube UI

Use sonar-project.properties
```
sonar.issue.ignore.multicriteria=e1

sonar.issue.ignore.multicriteria.e1.ruleKey=java:S1068
sonar.issue.ignore.multicriteria.e1.resourceKey=**/model/*.java
```

### References

* https://docs.sonarsource.com/sonarqube-server/latest/

