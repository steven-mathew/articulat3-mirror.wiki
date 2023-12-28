### Installation

In order to set up your local environment, follow these steps:
1. Clone the repo

```bash
git clone git@github.com:csc301-2023-fall/project-44-toronto-intelligence-m.git
```

2. Install [Nix](https://nixos.org/download)

```bash
sh <(curl -L https://nixos.org/nix/install) --daemon
mkdir -p ~/.config/nix && echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

3. Run Nix

```bash
nix develop
```

### Usage

For the following commands, ensure you are running Nix, as shown [above](#installation). Also, ensure the following commands are running in separate terminals.

Starting the client:
```bash
cd client
pnpm install
pnpm run dev
```

The following environment variables need to be exported. Ensure that you are in the staging workspace for both gcloud and digitalocean.

```bash
cd terraform/digitalocean
terraform workspace select staging
export TEMPORAL_SERVER_HOST_PORT="$(terraform output -raw public_ip_address):7233"
```

```bash
cd terraform/gcloud
terraform workspace select staging
mkdir ../../secrets/ && terraform output -raw cs_creds > ../../secrets/credentials.json
export GOOGLE_APPLICATION_CREDENTIALS=secrets/credentials.json
export GCS_BUCKET_NAME=articulate-store-staging
```

Starting the server:
```bash
PORT=8080 go run cmd/main.go
```

### Testing

When running tests, ensure you are running Nix (as shown [above](#installation)).

Frontend testing:
```bash
# pnpm run test will ask you to install jsdom. Install and re-run the tests
cd client
pnpm run test
```

Backend testing:
```bash
# In the root:
go test ./...
```
