# Notes

- we need to define the secrets before the deployment so we can use them in the deployment.
- Always keep the service part within the deployment file and separated by --- characters in yaml


How to make external service which is exposed to outside?
using type: LoadBalancer as attribute in the selector and also provide the nodePort in the sevice having range between 30000 - 32767