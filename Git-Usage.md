### INDEX
* Avoid asking username


### Avoid asking username (HTTPS connection)

As a default, git will always ask for your username and password if you have your connection set up for an HTTPS connection. [Storing your credential](https://git-scm.com/book/es/v2/Git-Tools-Credential-Storage) is usually not a safe practice, but storing your username should not be so terrible and reduces in half the hassle in your pushes. 

Check the `.git/config` file and add your username in the "url" section of the desired remote. For example, it should read something like `url = https://username@repository-url.com`.


### Avoid asking username (HTTPS connection)