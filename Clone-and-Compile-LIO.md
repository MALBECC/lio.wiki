
### Cloning LIO

The easiest way to get a copy of LIO is to clone it using the https protocol. You don't need a github account for downloading content this way (cloning and pulling), so it is specially useful for users. The following command will create a folder named "local_lio" and will download there the code (you can change that name). Whenever you wish to update it, just run `$ git pull` from anywhere inside that folder.

>$ git clone https://github.com/nanolebrero/lio local_lio

Those two commands are the only git commands you need to know for using our production code (the master branch).

Developers will always need an account for pushing content, and when using this protocol git will ask for their github username and password for authentication. For those concerned with security issues, github also offers the option of two-factor authentication and interacting via ssh protocol using an ssh key. More information is available [here](https://help.github.com/articles/which-remote-url-should-i-use/).

***
### Compiling LIO

***
### Compiling AMBER with LIO

> $ export AMBERHOME=/dir/to/amber/

> $ export LIOHOME=/dir/to/lio/

> $ ./configure -lio -noX11 [-netcdfstatic -nofftw3] gnu

> $ make clean

> $ make install


***
### Sources

* https://gist.github.com/grawity/4392747
* http://stackoverflow.com/questions/29297154/git-invalid-username-or-password
* http://stackoverflow.com/questions/20913962/github-authentication-failing-over-https-returning-wrong-email-address/21374369#21374369

