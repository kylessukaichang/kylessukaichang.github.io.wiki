* [docker: “build” requires 1 argument. See 'docker build --help'][9]
  * > You need to add a dot, which means to use the Dockerfile in the local directory.  
    > For example:  
    > docker build -t mytag .     
* [docker: error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect][10]
  * > Get-Service docker | Restart-Service  
    > Get-WinEvent -logname application | where ProviderName -eq docker | sort TimeCreated  

[9]:<https://stackoverflow.com/questions/28996907/docker-build-requires-1-argument-see-docker-build-help>
[10]:<https://stackoverflow.com/questions/67160140/docker-error-during-connect-in-the-default-daemon-configuration-on-windows-th>