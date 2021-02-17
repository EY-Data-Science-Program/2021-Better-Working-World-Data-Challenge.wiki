### Deployment fails

If your deployment fails with `"code":"DeploymentFailed"` and `"code":"ConflictingUserInput"`, have a closer look at the entire error message. Should the error message contain the following: 

    Disk DatadiskCubeInABox already exists in resource group EY-DATACHALLENGE.

then an old disk from a previous deployment is left over and Azure refuses to overwrite it. Simply delete this disk first in the Azure Portal (search for `Disk` and delete the one called `DatadiskCubeInABox`) and try again to deploy a new environment.

### Jupyter notebook doesn't load / website can't be reached

Either your VM was stopped or your IP has changed. To rule out the former, make sure your VM is running by going to the Azure portal and verifying that the VM's status is shown as `Running`. For the latter, remember that for security reasons we limited access to your VM based on your IP address. That address might have changed since your first deployment. [See here](./Dynamic-IP-Addresses) for how to update the settings and allow access.
