## Maven Project

The file pom.xml contains dependencies and their management info. It needs cleanup periodically, such as removing unused packages due to code change, or replacing the obsolete one which has no updates, or update to use the latest version if the package is actively supported.

### Package Update

#### Package Replacement

#### Version Upgrade

unzip the .jar ball and search for the package version
```
unzip -l target/your-service.jar | grep your-package
```

If a transitive package containing vulnerabilities, consider to use \<dependencyManagement\> block to update its version, or exclude it in the direct dependency if not used like the following:
```
<dependency>
  <groupId>abcdef</groupId>
  <artifactId>uvwxyz</artifactId>
  <version>x.x.x</version>
  <exclusions>
    <exclusion>
      <groupId>abc</groupId>
      <artifactId>xyz</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

If the direct dependent package is a fat jar which the above standard exclusion won't work, you may consider to find its replacement, or use maven-shade-plugin with filters to exclude it during the package phase.

## Go Project

go.mod and go.sum

### Upgrade
