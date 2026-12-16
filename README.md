# Azure Infrastructure with Terraform — Practice

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Azure CLI](https://img.shields.io/badge/Azure_CLI-0078D4?style=flat-square)
![Virtual Network](https://img.shields.io/badge/Virtual_Network-0078D4?style=flat-square)

Hands-on infrastructure-as-code practice covering Azure virtual networks, subnets, network security groups, Linux virtual machines, virtual machine scale sets, Application Gateway and autoscaling.

## Practice directories

- `custom-network-vm/` — Virtual network, subnet, network security group and Linux VM.
- `Loadbalancer-asg/` — VM scale set, Application Gateway, shared image and autoscaling.
- `vmss-appgateway-network/` — VM scale set, Application Gateway, networking and autoscaling.

> **Learning material:** Based on starter files and instructions supplied by my instructor. This repository documents hands-on practice rather than original authorship of the starter code. Public redistribution is subject to the original author's permission.

> **Before deploying:** The lab contains hardcoded administrator passwords and example subscription settings. Do not deploy as-is. Rotate any credentials used in real environments, configure secure authentication, restrict network access and review costs.

---

## Original documentation (unchanged)

### Installation of azure cli windows
# Run this command on power shell
```
winget install --exact --id Microsoft.AzureCLI
```
### provide azure login
```
az login --use-device-code
```
### Then copy the link shown on your cli 
### paste that link on azure account logined brosewr 
### enter the code shown on cli
### then approve azure cli access yes
```
az account show
```
