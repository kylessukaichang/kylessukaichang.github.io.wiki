* [docker: “build” requires 1 argument. See 'docker build --help'][9]
  * > You need to add a dot, which means to use the Dockerfile in the local directory.  
    > For example:  
    > docker build -t mytag .     
* [docker: error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect][10]
  * > Get-Service docker | Restart-Service  
    > Get-WinEvent -logname application | where ProviderName -eq docker | sort TimeCreated   
* [docker : docker: Error response from daemon: Conflict. The container name "/myapp" is already in use by container
 "8741ad629e4e51dbffe7f3a7fc658a256775f4494fd3ad18ad7df084819ae049". You have to remove (or rename) that containe
r to be able to reuse that name.][11]
  * > Instead of command: docker run  
    > You should use:  
    > docker start **CONTAINER ID**  
    > because the container is already exist  

[9]:<https://stackoverflow.com/questions/28996907/docker-build-requires-1-argument-see-docker-build-help>
[10]:<https://stackoverflow.com/questions/67160140/docker-error-during-connect-in-the-default-daemon-configuration-on-windows-th>
[11]:<https://stackoverflow.com/questions/31676155/docker-error-response-from-daemon-conflict-already-in-use-by-container>