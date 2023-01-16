### Gradle Project

It uses a Groovy-based Domain Specific Language (DSL) for creating project structure. 

### Gradle Node Plugin

To install the [Gradle Node Plugin](https://github.com/node-gradle/gradle-node-plugin) to run NodeJS script in your build, you can use the following plugins DSL in the file build.gradle to download and unpack the NodeJS package into .gradle folder:
```
plugins {
  id "com.github.node-gradle.node" version "3.1.1"
}
```

with the tasks to run
```
task runTest (type: NpmTask, dependsOn: 'npmInstall') {
  args = ['run', 'test:unit']
}

task cleanDist (type: NpmTask, dependsOn: 'npmInstall') {
  delete 'dist'
}
```

You can also use the following to configure the node version, npm version, url to download, etc
```
node {
  version = '16.14.0'
  npmVersion = '6.12.0'
  distBaseUrl = 'https://nodejs.org/dist'
  download = true
  workDir = file("your_work_directory")
  ...
}
```

### References

https://gradle.org/