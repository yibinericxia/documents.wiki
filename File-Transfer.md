## SFTP

### Tools

Filezilla a free and open-source, cross-platform FTP application.

sftp commands for mac/linux users:
- connect via ssh key: sftp -i <key-file> <username>@<public-ip>
- connect via password: sftp <username>@<public-ip>

scp historically use legacy RCP protocol over SSH, now uses SFTP for more security and flexibility.

### Software Implementation

The Java based project can consider to use the [JSch](https://mvnrepository.com/artifact/com.github.mwiede/jsch) package. JSch is an implementation of SSH2 which enables SFTP

## Transfer as Object with path mimicking file folders

### Blob

### MinIO