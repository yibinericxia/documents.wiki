## Docker image scan for vulnerabilities

### trivy

Free and Open-source

* Scan
```
trivy image your-image
trivy fs --scanners vuln [--include-dev-deps] [--format json] my-dir/
```

### wizcli

* Authenticate
```
wizcli auth [--use-device-code]
```

* Scan a local docker image with results by different policy hits (BLOCK, AUDIT, DISABLED)
```
wizcli scan container-image [--by-policy-hits=DISABLED] your-docker-image
```

### References
* https://github.com/aquasecurity/trivy
* https://www.wiz.io/
