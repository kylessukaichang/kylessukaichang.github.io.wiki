* [Azure Fundamentals part 1: Describe core Azure concepts](https://docs.microsoft.com/en-us/learn/paths/az-900-describe-cloud-concepts/)
  * [Describe core Azure architectural components](https://docs.microsoft.com/en-us/learn/modules/azure-architecture-fundamentals/)
    * To switch Directory first from Default Directory to Microsoft Learn Sandbox vis clicking account link at top right corner.  
  
      * Resource '{Custom App Service Plan Name}' was disallowed by policy.(Code: Request disallowed by Policy)
        * The client '{Client Name}' with object id '{object id}' does not have authorization to perform action 'Microsoft.Authorization/policyAssignments/read' over scope '/providers/Microsoft.Management/managementGroups/triplecrown2/providers/Microsoft.Authorization/policyAssignments/7bb64c0aa90247de8b4491c3' or the scope is invalid. If access was recently granted, please refresh your credentials.  
          *  [Quickstart: Create a policy assignment to identify non-compliant resources](https://docs.microsoft.com/en-us/azure/governance/policy/assign-policy-portal)  
             *  assignment  
                * a policy that has been assigned to take place within a specific scope.
        * Solution: App Service Plan/Location => Southeast Asia.  
          * The Location seems to depend on user's situation. You have to try to switch different locations.  
            * Due to the impact of the global health pandemic, Azure resources are being prioritized towards health and safety organizations. You may experience some issues when you deploy resources used in the exercises. Please try again or choose a different region. For more information, see Azure blog post - Update #3: Business continuity with Azure.  

      * Resource '{Custom DB Server Name}' was disallowed by policy.(Code: Request disallowed by Policy)  
        * Solution: Database Provider => MySQL in App.  
          * **Azure Database for MySQL** is a first party service that provides a managed database service for app development and deployment that allows you to stand up a MySQL database in minutes and scale on the fly on the cloud you trust most.  
          * **MySQL in-app** is an Azure App Service feature that provides a MySQL database for your web app that shares all resources within your App Service Plan. 
   *  Knowledge check 
      * Management groups: be used to manage governance across multiple Azure subscriptions
      * Azure subscription: a logical unit of Azure services that links to an Azure account
      * Resources: be in only one resource group and pplied to the resource group.
      * Azure subscription: a logical unit of Azure services.