# [CHOCOLATEY][1]
* Introduction
  * THE PACKAGE MANAGER FOR WINDOWS
  * Modern Software Automation
* [Installation][2]  
  1. using an administrative shell
  2. Install with powershell.exe
  3. <code>Get-ExecutionPolicy</code>
     * If it returns Restricted, then
       * <code>Set-ExecutionPolicy AllSigned</code> or
       * <code>Set-ExecutionPolicy Bypass -Scope Process.</code> 
  4. <code>Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))</code>  
  5. Type 
     * <code>choco</code> or 
     * <code>choco -?</code>  
* [Getting Started][3]
* [Guides][4]
  

[1]:<https://chocolatey.org/>
[2]:<https://chocolatey.org/install>
[3]:<https://docs.chocolatey.org/en-us/getting-started>
[4]:<https://docs.chocolatey.org/en-us/guides/>