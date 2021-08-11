* [docker: error during connect: In the default daemon configuration on Windows, the docker client must be run with elevated privileges to connect][10]
  * > Get-Service docker | Restart-Service  
    > Get-WinEvent -logname application | where ProviderName -eq docker | sort TimeCreated  

[10]:<https://stackoverflow.com/questions/67160140/docker-error-during-connect-in-the-default-daemon-configuration-on-windows-th>