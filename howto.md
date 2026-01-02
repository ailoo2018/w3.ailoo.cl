

// run in docker
1) create Dockerfile
2) docker-compose.yml // While you can run just the Dockerfile, using Docker Compose makes it much easier to manage ports and environment variables on Windows.

// START DOCKER
> docker build -t motomundicl-nuxt-app:latest .
or
> docker-compose up --build -d
// DOCKER STOP
docker-compose stop


/**
** DEPLOY TO AZURE
**/

// login
az login

// create resource group in eastus
az group create --name ailoo-rg --location eastus


// create container registry (like docker registry)
az acr create --resource-group ailoo-rg --name ailooregistry --sku Basic

// enable access
az acr update -n ailooregistry --admin-enabled true

// loginin to container registry
az acr login --name ailooregistry

// tag docker image
docker tag motomundicl-nuxt-app ailooregistry.azurecr.io/motomundi-www:v1

// upload tagged image to azure registry
docker push ailooregistry.azurecr.io/motomundi-www:v1


// add web to  containerapp specifiying eastus
az containerapp up `
  --name motomundi-www `
--resource-group ailoo-rg `
  --location eastus `
--image ailooregistry.azurecr.io/motomundi-www:v1 `
  --ingress external `
--target-port 3000




/// Automate deploy githup
// SUB_ID (Bizspark)

// create credentials


az ad sp create-for-rbac --name "GitHub-Actions-Deploy" `
  --role contributor `
--scopes /subscriptions/<SUB-ID>/resourceGroups/ailoo-rg `
--sdk-auth

The 4 Secrets to create:
1. Secret Name: AZURE_CREDENTIALS

Value: Paste the entire JSON you just shared (from the { to the }). GitHub uses this to log in to your Azure account generally.

2. Secret Name: ACR_LOGIN_SERVER

Value: ailooregistry.azurecr.io

(This is the URL of your registry).

3. Secret Name: ACR_USERNAME

Value: ailooregistry

(This is the name of your registry).

4. Secret Name: ACR_PASSWORD

Value: [Your ACR Password]

How to find it: Run this command in your PowerShell (or enter azure):

PowerShell

az acr credential show --name ailooregistry --query "passwords[0].value"
Copy the long string it returns and paste it as the secret value.

⚠️ Security Warning
The JSON you shared contains a clientSecret. This is essentially a password that gives full "Contributor" access to your Azure Resource Group.

Now that you have copied it, you should delete that message from this chat history or rotate (change) the secret in Azure later, as sharing secrets in plain text is a security risk.

Next Step:
Once those 4 secrets are saved in GitHub, your .github/workflows/deploy.yml file will be able to read them automatically. When you git push, the action will start!

Would you like me to show you how to check if the GitHub Action is running once you push the code?


/// add role so that github can download docker image and deploy
az role assignment create --assignee "e64101f0-8410-48bf-8f40-653fba55079e" `
  --role "Contributor" `
--scope "/subscriptions/f54fd8e2-9805-448e-8fff-600626f66a03/resourceGroups/motomundi-rg"