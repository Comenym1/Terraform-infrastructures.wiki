# Terraform scripts for deploying infrastructures in COMENYM project.

## Resources include: 
* App services
* Databases
* Storage Account
* Azure Kubernetes
* Azure Virtual Network.
* Azure Keyvault


## Naming Convention: 
* projectname + Resourceshortname all in lower case
* examples: comenym1VM or comenym1frontend or comenym1backend or comenym1sql or comenym1vnet

## Resource group name
* comenym1RG

## Example of how you can use your variables in your script

**for variables.tf :**
variable "RG" {
  type        = string
  description = "the name of the resource group"
  default     = "comenym1rg"
}
variable "location"{
type = string
description = "the name of the region"
default = "West Europe"

**In your main.tf:**
resource "azurerm_resource_group" "app_service" {
  name     = var.RG
  location = var.location
}

## .Gitignore
* After initializing terraform init
* kindly keep your lock files in .gitgnore, so that it is not pushed to this repository or your branch
