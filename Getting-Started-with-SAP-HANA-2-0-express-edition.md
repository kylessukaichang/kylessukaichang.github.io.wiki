* [Getting Started with SAP HANA 2.0, express edition (Virtual Machine Method)](https://help.sap.com/viewer/8c3bbc4a904d42efac77c09da0bccf64/2.0.040/en-US) 
  * Import the ova  
    * VMware Player and Device/Credential Guard are not compatible. VMware Player can be run after disabling Device/Credential Guard. Please visit http://www.vmware.com/go/turnoff_CG_DG for more details.
      * ["VMware Workstation and Device/Credential Guard are not compatible" error in VMware Workstation on Windows 10 host (2146361)](https://kb.vmware.com/s/article/2146361)  
      * [Manage Windows Defender Credential Guard](https://docs.microsoft.com/en-us/windows/security/identity-protection/credential-guard/credential-guard-manage#disable-windows-defender-credential-guard)  
        * Windows 10/Setting/Windows Security/Device Security/Core Isolation/Virtualization-based Security  
          * [Disable Core Isolation Setting?](https://answers.microsoft.com/en-us/windows/forum/windows_10-other_settings/disable-core-isolation-setting/55969812-d407-4c02-9153-e0e7e25a165f)  
            * Disable driver signature enforcement
            * disable Secure Boot
            * [Virtualization-based Security (VBS)](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs)   
        * [Windows Defender Device Guard and Windows Defender Credential Guard hardware readiness tool](https://docs.microsoft.com/en-us/windows/security/identity-protection/credential-guard/dg-readiness-tool) 
        * [Windows Defender Device Guard deployment guide](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/windows-defender-application-control-deployment-guide)  
    * Error while powering on: Transport (VMDB) error -14: Pipe connection has been broken.  
  * Login & Password
    * [Start SAP HANA, express edition Server](https://help.sap.com/viewer/8c3bbc4a904d42efac77c09da0bccf64/2.0.040/en-US/6b3090fbfef64012a05475a833a7e77a.html)  
      * Step 3: Log in
