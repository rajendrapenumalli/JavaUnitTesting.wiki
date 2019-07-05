### jacoco -Gradle Integration

* Starting from Gradle 1.6, it’s now a supported plugin. Enabling the task is easy, just add
```
apply plugin: 'jacoco'

jacocoTestReport {
    group = "Reporting"
    description = "Generate Jacoco coverage reports (after running the tests) "
    additionalSourceDirs = files(sourceSets.main.allJava.srcDirs)
}

```
1. Add above lines to _**build.gradle**_ and then 
1. Run test with command:  _**./gradlew test jacocoTestReport**_
1. Reports Directory Will be generated: _**build/reports/jacoco/test/html/index.html**_


Reference:
https://stackoverflow.com/questions/49879009/what-is-the-difference-between-jacoco-branch-coverage-and-sonar-condition-covera
 
