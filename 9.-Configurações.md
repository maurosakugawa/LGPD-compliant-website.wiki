### Use o script abaixo para entrar na sua conta Azure e criar os recursos necessários para usar o Secret Vault da Azure

```shell
#!/usr/bin/env bash

SECRET_VAULT=${1:-Customer-Keys}
RESOURCE_GROUP=${2:-LGPDCompliantWebsite}
LOCATION=${3:-eastus}

# Entrar na Azure
az login --use-device-code

# Criar resource group
az group create --name "$RESOURCE_GROUP" --location "$LOCATION"

# Criar Key Vault
az keyvault create --name "$SECRET_VAULT" --resource-group "$RESOURCE_GROUP" --location "$LOCATION"

# Criar service principal para autenticar no app
# Copie a saída desse comando para as variáveis de ambiente citadas abaixo
az ad sp create-for-rbac --name "http://$SECRET_VAULT" --skip-assignment

# Adiciona permissão de mudança para o service principal
az keyvault set-policy --name "$SECRET_VAULT" --spn "$AZURE_CLIENT_ID" --secret-permissions set
```

**Após executar o script acima, adicionar as variáveis de ambiente abaixo no arquivo _.env_ na raíz do projeto com a saída do comando `az ad sp create-for-rbac` especificado acima.**

```shell
AZURE_CLIENT_ID="[Mudar com o valor do atributo AppId]"
AZURE_CLIENT_SECRET="[Mudar com o valor do atributo Password]"
AZURE_TENANT_ID="[Mudar com o valor do atributo Tenant]"
SECRET_VAULT_URI="[Url do Vault]"
```