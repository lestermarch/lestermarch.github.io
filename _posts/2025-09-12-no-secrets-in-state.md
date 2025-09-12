---
layout: post
title: "No Secrets in State: Terraform Ephemeral Values on Azure"
author: Lester March
tags: [terraform]
---

[Ephemeral values](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral) in Terraform let
you generate and use secrets without writing them to plan or state. In this post we use them with AzureRM write-only
arguments and AzAPI actions to keep SQL admin passwords and Log Analytics keys out of state.

<!--more-->

Why does this matter? Historically, the common pattern was to mark inputs/outputs as `sensitive`. That stops Terraform
from echoing sensitive values to the console during deployments, which is great, but those values still end up persisted
in state. Instead, ephemeral values are computed at deployment time, used where needed, and then, crucially, **not**
persisted into state.

On Azure, this lands nicely in day-to-day provisioning. Think about generating a
[`random_password`](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password), storing it
as a Key Vault Secret, and using it to provision a SQL Server. This is a classic case where you would want Terraform to
create the value, store it in a proper secret store, get resources provisioned, and then forget it ever existed:

```terraform
# Create a random 32 character password
ephemeral "random_password" "sql_administrator_password" {
  length           = 32
  override_special = "[]{}(),;?=!@"
}

# Store it in Key Vault
resource "azurerm_key_vault_secret" "sql_administrator_password" {
  key_vault_id     = var.key_vault_id  
  name             = "sql-admin-password"
  value_wo         = ephemeral.random_password.sql_administrator_password.result
  value_wo_version = 1
}

# Use it to provision a SQL Server
resource "azurerm_mssql_server" "example" {
  name                = "sql-example-01"
  location            = "uksouth"
  resource_group_name = "rg-example-uks"

  administrator_login                     = "BobbyTables"
  administrator_login_password_wo         = ephemeral.random_password.sql_administrator_password.result
  administrator_login_password_wo_version = 1
  minimum_tls_version                     = "1.2"
  version                                 = "12.0" 
}
```

In the above example, using the
[ephemeral version of the `random_password` resource](https://registry.terraform.io/providers/hashicorp/random/latest/docs/ephemeral-resources/password) means the result won't be persisted to state. If you were to use the
[regular `random_password` resource](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/password)
(i.e., the normal pattern pre-Terraform 1.11), that value would be written to state. Note that here with the AzureRM
provider, we must specify the _write-only_ (`_wo`) and _write_only_version_ (`_wo_version`) attributes when passing in
ephemeral values.

I also stumbled onto another handy use case while migrating modules to the AzAPI provider. In this example, I'm building
a Container Apps Environment (`Microsoft.App/managedEnvironments`) and want to configure logging to Log Analytics. That
requires the Log Analytics Workspace `customerId` and `sharedKey`. Fetching the `customerId` is easy, as it is directly
exposed as a property of the resource. However, `sharedKey` must be fetched by calling the Log Analytics Workspace's
`listKeys` action. Thankfully, the AzAPI provider has an
[`azapi_resource_action`](https://registry.terraform.io/providers/Azure/azapi/1.12.1/docs/resources/azapi_resource_action)
resource you can use to call these actions. Importantly, this resource type is also supported as an ephemeral resource,
meaning we can now run actions, retrieve sensitive values, use them in resource provisioning (such as in this case with
our Container Apps Environment), and ensure those sensitive values are not persisted to state. Below is a worked example:

```terraform
# Module inputs
variable "log_analytics_workspace" {
  description = "The resource and customer IDs for the Log Analytics Workspace."
  type = object({
    customer_id = string
    id          = string
  })
}

# Get the sensitive shared key from Log Analytics
ephemeral "azapi_resource_action" "log_analytics_workspace_key" {
  type = "Microsoft.OperationalInsights/workspaces@2025-02-01"

  action      = "listKeys"
  resource_id = var.log_analytics_workspace.id

  response_export_values = {
    primary = "primarySharedKey"
  }
}

# Use it to provision a Container Apps Environment with logging to Log Analytics
resource "azapi_resource" "container_apps_environment" {
  type = "Microsoft.App/managedEnvironments@2025-01-01"

  name      = "cae-example-01"
  location  = "uksouth"
  parent_id = "/subscriptions/..."

  sensitive_body = {
    properties = {
      appLogsConfiguration = {
        destination = "log-analytics"
        logAnalyticsConfiguration = {
          customerId = var.log_analytics_workspace.customer_id
          sharedKey  = ephemeral.azapi_resource_action.log_analytics_workspace_key.output.primary
        }
      }
    }
  }

  response_export_values = [
    "properties.defaultDomain"
  ]
}

# Module outputs
output "default_domain" {
  description = "The default domain of the Container Apps Environment."
  value       = azapi_resource.container_apps_environment.output.properties["defaultDomain"]
}
```

Above, we call the `listKeys` action using an ephemeral `azapi_resource_action`. This returns an object with two
properties (`primarySharedKey` and `secondarySharedKey`). In this case, we specify a `primary` attribute on the
`azapi_resource_action` using the retrieved `primarySharedKey` as the value. Then, when provisioning the Container Apps
Environment, we reference that `primary` property, passing it in as the value for our Log Analytics shared key.

Note that when using ephemeral values with AzAPI resources, the `sensitive_body` must be used for any blocks
containing ephemeral values. Ordinarily you would use the standard `body` block. At deployment time, the `body` and
`sensitive_body` blocks are merged and sent to Azure Resource Manager for provisioning. Any content specified in the
`sensitive_body` is not persisted to state, just the same as ephemeral resources.
