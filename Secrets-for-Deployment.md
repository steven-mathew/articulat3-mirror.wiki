>[!WARNING]
>Be sure to read the section on deployment before proceeding.

Application secrets are stored inside Vault. In the deployment section, we added GCS credentials to the vault. For deployment through Github Actions, we need the following secrets:

- DROPLET_SSH_PRIVATE_KEY_(STAGING/PRODUCTION)

```bash
cd terraform/digitalocean
terraform workspace select staging # do the same for production

terraform output -raw droplet_ssh_private_key > /tmp/droplet_ssh_private_key.pem
chmod 0600 /tmp/droplet_ssh_private_key.pem
ssh -i /tmp/droplet_ssh_private_key.pem root@$(terraform output -raw public_ip_address) "cat ~/.ssh/id_rsa"
```

- INGRESS_DROPLET_IP_(STAGING/PRODUCTION)
```
cd terraform/digitalocean
terraform workspace select staging; terraform output -raw public_ip_address
```


- VAULT_UNSEAL_(STAGING/PRODUCTION)
```
cd terraform/digitalocean
terraform workspace select staging # do the same for production

terraform output -raw droplet_ssh_private_key > /tmp/droplet_ssh_private_key.pem
chmod 0600 /tmp/droplet_ssh_private_key.pem
ssh -i /tmp/droplet_ssh_private_key.pem root@$(terraform output -raw public_ip_address) "tail -n13 /var/log/cloud-init-output.log"
```