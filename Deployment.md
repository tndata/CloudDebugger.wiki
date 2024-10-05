# Deployment


## Technical details
The Cloud Debugger is implemented and deployed as a standard ASP.NET Core 8 based application and it has been developed to be hosted by these services:
* Azure App Services
  - Windows
  - Linux
  - Linux Container
* Azure Container Instances
* Azure Container Apps

## Requirements
* Docker must be running locally to be able to build the container image locally.
* You must be logged in to Azure in PowerShell.

## Deployment scripts
Included in the **\AzureDeploymentScripts** folder is a set of PowerShell scripts that will automatically deploy the service to Azure. All these scrips has been built to deploy the application without any need to configure anything in Azure. 

### Scripts
* _Settings.ps1 - Contains the deployment settings like names and resource groups and you must update these settings fo your environment.
* DeleteAllResources.ps1 - Will delete the entire resource group.
* GetUrlToAllDeployments.ps1 - Will give you a list of the URLs to each service and also create shortcuts in the current folder to each service.

### Build and deploy scripts
* BuildAndDeployAll.ps1 - This script will deploy to all five services by calling all the scripts below.
* BuildAndPushDockerImage.ps1 - Will build the container locally and then push it to the Azure Container Registry.
* BuildDeploy-Linux-AppService.ps1 - Build and deploy to Azure App Service (Linux).
* BuildDeploy-Windows-AppService.ps1 - Build and deploy to Azure App Service (Windows)
* BuildDeploy-Container-Linux-AppService.ps1 - Build and deploy to Azure App Service (Linux Container).
* BuildDeploy-Container-Linux-ContainerInstance.ps1 - Build and deploy to Azure Container Instances.
* BuildDeploy-Container-Linux-ContainerApps.ps1 - Build and deploy to Azure Container Apps.





 











