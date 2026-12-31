# Azure AKS with Terraform

Terraform modules that build an AKS environment on Azure: virtual network, Application Gateway, container registry, Bastion and monitoring, with an Azure DevOps pipeline.

**Stack:** Terraform 1.2 to 1.4, azurerm 3, Azure DevOps  
**Status:** Old learning project, no longer maintained.

**Warning:** `pipelines/deploy.yaml` has `terraform destroy` turned on and `terraform apply` turned off, so a run deletes the environment.

## Configuration

Set the password of the Windows VM in `TF_VAR_vm_admin_password`. The pipeline takes it from its secret variable `vmAdminPassword`.

## Related repositories

- [mern-todo-app](https://github.com/namphuongtran/mern-todo-app): the app that runs on this cluster
- [mern-todo-aks-deploy](https://github.com/namphuongtran/mern-todo-aks-deploy): the Helm charts and manifests that deploy it
