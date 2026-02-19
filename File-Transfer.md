## SFTP

### Tools

Filezilla a free and open-source, cross-platform FTP application.

sftp commands for mac/linux users:
- connect via ssh key: sftp -i <key-file> <username>@<public-ip>
- connect via password: sftp <username>@<public-ip>

### Software Implementation

The Java based project can consider to use the [Jsch](https://mvnrepository.com/artifact/com.github.mwiede/jsch) package