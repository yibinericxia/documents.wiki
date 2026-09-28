## GitHub Packages

[GitHub Packages](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages) is a cloud platform for hosting and managing packages and it provides a place for your software development with source code and packages.

### npm registry

You can put the following in the .npmrc file:
```
@your-namespace:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=your-token
```

## Nexus Packages

Sonatype Nexus Repository is a dedicated system which you want more control and need caches remote dependencies locally for speeds up builds.

### npm registry

The simple .npmrc file can be as follows:
```
@your-namespace:registry=your-nexus-host-url/path-to-packages/
//://your-repo-endpoint
```
