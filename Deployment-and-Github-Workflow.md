[Commit Convention](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/blob/main/.github/commit-convention.md).

<!-- >* Describe your Git/GitHub workflow. Essentially, we want to understand how your team members share codebase, avoid conflicts and deploys the application.​
>* Be concise, yet precise. For example, "we use pull-requests" is not a precise statement since it leaves too many open questions - Pull-requests from where to where? Who reviews the pull-requests? Who is responsible for merging them? etc.
>* If applicable, specify any naming conventions or standards you decide to adopt.
>* Describe your overall deployment process from writing code to viewing a live application
>* What deployment tool(s) are you using? And how?
>* Don't forget to briefly justify why you chose this workflow or particular aspects of it!
-->

### Pull Requests
[Pull Request Template](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/blob/main/.github/pull_request_template.md?plain=1#L4).

We tracked our progress on issues and feature stories on [Github Projects](https://github.com/orgs/csc301-2023-fall/projects/3). Please make sure to read the [Contributing Guide](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/blob/main/.github/CONTRIBUTING.md) before making a pull request!

### Deployment Tools

This application is composed of a frontend, backend, and task cluster. Both the frontend and backend are hosted on DigitalOcean while the task workers are hosted on UofT GPU nodes. We use terraform workspaces to create staging and production environments.

We use terraform to provision the resources we need on Google Cloud.

*See [terraform/gcloud/](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/tree/main/terraform/gcloud) directory for the steps to deploying these resources.*

We also use terraform to provision the Droplets on DigitalOcean. These files are based on these files from [fermyon](https://github.com/fermyon/installer/blob/main/digitalocean/README.md). The modifications we add allow multiple workspaces (i.e. multiple environments for staging and prod).

*See [terraform/digitalocean/](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/tree/main/terraform/digitalocean) directory for the steps to deploying these resources.*

Once these are provisioned, we will add credentials for the GCS store. You can create an SSH tunnel which is outlined above. This allows you to run the vault commands locally (and view the webpage in your browser at 127.0.0.1:8200).

```bash
# ssh into the development and staging droplets and run: tail -n15 /var/log/cloud-init-output.log
# ensure that you export the following into your local shell:

export VAULT_ADDR=http://localhost:8200
export VAULT_TOKEN=devroot
export VAULT_UNSEAL=...
```

Then run the following for both staging and production.

```bash
terraform workspace select staging # and production
cd terraform/gcloud
terraform output -raw cs_creds > credentials.json
vault kv put secret/gcs cert=@credentials.json
```

Then add the following vault policy:

```bash
echo 'path "secret/*" { capabilities = ["create", "read", "update", "patch", "delete", "list"] }' | vault policy write read-secret -
```

Now, add the necessary [GitHub secrets](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/wiki/Secrets-for-Deployment) and use the actions script: **Deploy Articulate frontend and backend** to deploy the web server. Our actions script also allows you to specify the release, tag, commit-sha through the actions tab (as well as if this is a staging or production deployment).

### Provisioning workers

> [!NOTE]
> To proceed with the following steps, you will need a server with access to an NVIDIA GPU. Please install the necessary NVIDIA and CUDA drivers required by [MVDream-threestudio](https://github.com/bytedance/MVDream-threestudio).

You first need to configure the workers to pull from the repo through the following script in [dev/](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/tree/main/dev/). You will want to copy the public key output of this command to your [GitHub account settings](https://github.com/settings/ssh/new).

```bash
# -u the host on the machine to ssh into
# -s the server the worker is in
# -e the email associated with your GitHub for cloning from the repo

# Note: the port is defaulted to 22.

./ssh-configure-keys.sh -p 2233 -u mathe142 -s tisl-ws-22-1.utm.utoronto.ca -e ste.tho.mat@gmail.com
```

#### Nomad provisioning

Ensure that the ingress droplets can ssh into the worker nodes:

First, `ssh` into a droplet (be sure to select the appropriate terraform workspace).

```bash
cd digitalocean
ssh -i /tmp/droplet_ssh_private_key.pem root@$(terraform output -raw public_ip_address)
```

Then, add rsa key into the authorized keys of the worker.

```bash
cat ~/.ssh/id_rsa.pub | ssh b@B 'cat >> .ssh/authorized_keys'
```

Once this is configured, use the action script: **Deploy worker** and every deployment will be automated from then on. Our actions script allows you to specify if this worker is a staging or production worker (as well as the commit-sha and tag).

Note that you may want to test out manual provisioning from the droplets first.

#### Manual provisioning

See [dev/workers/](https://github.com/csc301-2023-fall/project-44-toronto-intelligence-m/tree/main/dev/workers) directory for the scripts to start workers.

This is a manual way of running the workers. It's a good idea to see if this is working after you've configured the ssh keys in the droplet. 

```bash
# -u the host on the machine to ssh into
# -s the server the worker is in
# -t is the temporal host port. It should be your public (staging/production) 
# ingress droplet ip plus `:port` (always 7233) depending on your needs.
# -f is the backend of the webserver

# Note: the port is defaulted to 22.

./run-worker.sh -p 2233 -u <user> -s tisl-ws-22-1.utm.utoronto.ca -t <temporal_host>:7233 -f https://www.<ingress_droplet_ip>.sslip.io
```