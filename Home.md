### Below command is run in the beginning from the directory where terraform files are present.It confirm the provider from the .tf files and download necessary plugins.It has to be run whenever a .tf file is to be applied from a new directory. 

terraform init 

### It outputs an overview of what all changes will be made if the codes are applied.

terraform plan

### Changes mentioned in the file will be applied after conforming once more from the user.

terraform apply

terraform graph