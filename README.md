# CST8918 - DevOps: Infrastructure as Code  
# Lab 06 - Terraform IaC Integration Testing with Terratest
## Student Information

**Name:** Khalid Amchat  

**Student ID**: 041125350

**Semester**: Spring 2026

## Overview

This lab builds on the previous Terraform Azure web server deployment by adding automated Infrastructure as Code integration tests using **Terratest**. Terratest is a Go testing framework used to validate real cloud infrastructure created by Terraform.

The goal of this lab was to confirm that the Azure Linux VM deployment works correctly and that important infrastructure components are created as expected.

## Repository

Starter repository:

```text
https://github.com/rlmckenney/cst8918-w24-a06-terratest
```

## Prerequisites

The following tools were required for this lab:

- Git
- Terraform
- Azure CLI
- Go
- Terratest
- Active Azure subscription

Terraform was used to manually test the infrastructure deployment before running automated tests:

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform destroy
```

## Manual Terraform Testing

Before adding automated tests, the Terraform deployment was tested manually.

The deployment created the following Azure resources:

- Resource group
- Virtual network
- Subnet
- Network security group
- Public IP address
- Network interface
- Linux virtual machine
- Apache web server

<img width="1091" height="745" alt="Screenshot 2026-07-08 181657" src="https://github.com/user-attachments/assets/d20bbd53-db9f-492b-be95-70d92d903a27" />

After running `terraform apply`, the VM was created successfully and the web server was accessible using the public IP address.

<img width="1057" height="522" alt="Screenshot 2026-07-08 213409" src="https://github.com/user-attachments/assets/cc2a9544-d250-49cb-85fa-1f9a7303200a" />

After verification, the resources were removed using:

```bash
terraform destroy
```

## Public IP SKU Fix

During testing, Azure returned an error when creating a Basic SKU public IP address:

```text
Cannot create more than 0 IPv4 Basic SKU public IP addresses for this subscription in this region.
```

To resolve this issue, the public IP configuration was updated to use a Standard SKU public IP with static allocation:

```hcl
resource "azurerm_public_ip" "webserver" {
  name                = "${var.labelPrefix}A05PublicIP"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Static"
  sku                 = "Standard"
}
```
## Location and VM Size Changes

The original lab configuration used a location and VM size that were not available for my Azure subscription during deployment. To complete the lab successfully, I updated the Terraform configuration to use the following values:

```hcl
location = "canadacentral"
```

The VM size was also changed to:

```hcl
size = "Standard_B2ats_v2"
```

## Terratest Setup

The Terratest files were placed inside the `test` folder.

From the `test` folder, Go was initialized:

```bash
go mod init github.com/GITHUB_USERNAME/cst8918-w24-a06-terratest
go mod tidy
```

The main test file used for this lab was:

```text
test/azure_webserver_test.go
```

The test was executed with:

```bash
go test -v azure_webserver_test.go
```

## Automated Tests Implemented

The Terratest test performs the following actions:

1. Runs `terraform init`
2. Runs `terraform apply`
3. Reads Terraform output values
4. Validates the deployed Azure resources
5. Runs `terraform destroy` after the test finishes

The cleanup is handled automatically using:

```go
defer terraform.Destroy(t, terraformOptions)
```

## Test 1: Confirm VM Exists

The first test confirms that the Azure Linux virtual machine exists in the expected resource group.

```go
assert.True(t, azure.VirtualMachineExists(t, vmName, resourceGroupName, subscriptionID))
```

This validates that Terraform successfully deployed the VM.

## Test 2: Confirm NIC Exists and Is Connected to the VM

The NIC name was retrieved from Terraform output:

```go
nicName := terraform.Output(t, terraformOptions, "nic_name")
```

Then Terratest was used to retrieve the NICs attached to the VM:

```go
nicNames := azure.GetVirtualMachineNics(t, vmName, resourceGroupName, subscriptionID)
assert.Contains(t, nicNames, nicName)
```

This confirms that the expected NIC created by Terraform is attached to the VM.

## Test 3: Confirm the VM Is Running the Correct Ubuntu Version

Terratest was used to retrieve the VM image information:

```go
vmImage := azure.GetVirtualMachineImage(t, vmName, resourceGroupName, subscriptionID)
```

The test validates the image publisher, offer, and SKU:

```go
assert.Equal(t, "Canonical", vmImage.Publisher)
assert.Equal(t, "0001-com-ubuntu-server-jammy", vmImage.Offer)
assert.Equal(t, "22_04-lts-gen2", vmImage.SKU)
```

This confirms that the deployed VM is using Ubuntu 22.04 LTS Jammy.

## Terratest Code Summary

The completed test uses Terraform outputs and Azure Terratest helper functions to validate the deployment.

```go
vmName := terraform.Output(t, terraformOptions, "vm_name")
resourceGroupName := terraform.Output(t, terraformOptions, "resource_group_name")
nicName := terraform.Output(t, terraformOptions, "nic_name")

assert.True(t, azure.VirtualMachineExists(t, vmName, resourceGroupName, subscriptionID))

nicNames := azure.GetVirtualMachineNics(t, vmName, resourceGroupName, subscriptionID)
assert.Contains(t, nicNames, nicName)

vmImage := azure.GetVirtualMachineImage(t, vmName, resourceGroupName, subscriptionID)
assert.Equal(t, "Canonical", vmImage.Publisher)
assert.Equal(t, "0001-com-ubuntu-server-jammy", vmImage.Offer)
assert.Equal(t, "22_04-lts-gen2", vmImage.SKU)
```

## Test Result

After running the test, the expected result was a successful test output:

<img width="1041" height="242" alt="Screenshot 2026-07-08 182002" src="https://github.com/user-attachments/assets/be038a98-2b1b-43b9-a4a5-1c7194330065" />

This confirmed that the infrastructure was deployed correctly and passed the required Terratest validation checks.


## Conclusion

This lab demonstrated how to use Terratest to automate testing for Terraform-based Azure infrastructure. Instead of only checking the deployment manually, Terratest verified that the VM exists, that the expected NIC is connected to the VM, and that the VM is using the correct Ubuntu image.

This improves confidence in the Terraform configuration and supports DevOps practices by adding automated validation to Infrastructure as Code deployments.

