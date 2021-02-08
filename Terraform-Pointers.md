**Terraform App Basic structure:** 
* Following config files are used as best practice.
   * `backend.tf` --> to save the infrastructure state in remote location.
   * `provider.tf` --> define the provider information: gcp or aws or azure, etc.
   * `output.tf` --> output of resource creation process.
   * `main.tf` --> We define the resources to be created/updated/etc.
   * `variables.tf` --> We define the variables.
* To download terraform provider + remote state: `terraform init`.
* To create an idea of new state based on current `terraform plan`.
* To initiate plan implementation `terraform apply`.
* Terrafrom [reference](https://learn.hashicorp.com/tutorials/terraform/google-cloud-platform-build) 