1. In infra/appService.bicep, add the name and value of the private key

![doc1](https://github.com/SSWConsulting/SSW.Website/assets/106663901/fe19ee4c-6ae4-4730-895d-41b8c8d0459d)

2. In infra/appService-create-pr-slot.bicep, do the same thing

![doc1](https://github.com/SSWConsulting/SSW.Website/assets/106663901/0605d6a1-b607-41f3-84e8-b72cf9ba08a8)

3. In .github/workflows/template-build.yml, add the key in 
* keyVault – Secrets

![doc2](https://github.com/SSWConsulting/SSW.Website/assets/106663901/58d729df-3cbc-48b3-b42d-782c87298c8a)

* Docker – Build and push

![doc3](https://github.com/SSWConsulting/SSW.Website/assets/106663901/2e0904f4-d1b9-4024-adf5-9abaf6b271b4)

4. In DockerFile, add the key as ARG and ENV properties

![doc4](https://github.com/SSWConsulting/SSW.Website/assets/106663901/e6803c4d-916e-4b68-8ed5-ce40315f0658)
