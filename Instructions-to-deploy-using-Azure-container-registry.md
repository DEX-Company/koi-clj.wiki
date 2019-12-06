## Process to build and deploy a new docker container for Koi

- Create a new resource group (in this case "DexIntegration")
- Create a new Azure ContainerRegistry (in this case "DexContainerRegistry")
- Get the Docker hub account username /password and create secrets. (This needs to be use admin user on the Github repo)
  - This is required if a VM is pulled from Docker, instead of Azure container registry
- Get the Azure Container Registry username/password and create secrets. This is visible under Access Keys in the Dex Container Registry page in the Azure portal.

Once this is done, any `push` on Git to the Koi repo will regenerate a new Koi Docker image with the label `dexcontainerregistry.azurecr.io/koi:develop`

## Process to run the docker instance using Azure Container instances.

- Create a container.yaml that describes the container (e.g. Koi) to be launched. 
- Run the container using the Azure command line example: `az container create --resource-group DexIntegration --file container_deployment/container.yaml`