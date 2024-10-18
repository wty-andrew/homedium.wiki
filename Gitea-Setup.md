## Starting Gitea

Comment out the minikube network in `docker/caddy/compose.yaml`, since minikube is not running yet

```yaml
services:
  caddy:
    networks:
    #   - minikube
      - default
```

Then, bring up caddy and gitea services with:

```bash
docker compose up caddy gitea -d
```

## Creating an Account

In the browser, open https://gitea.app.home.lab. Accept the default settings, and create an admin account at the bottom of the page. If no admin account is created here, the first registered user will be admin.

Register an account using the username `homedium`, as this name is specified in the image paths, e.g. `gitea.app.home.lab/homedium/<image>:<tag>`

## Setting up the Container Registry

Log in to the gitea container registry by running:

```bash
docker login gitea.app.home.lab -u homedium
```

Now you can build and push images to the gitea registry:

```bash
docker build src/frontend -t gitea.app.home.lab/homedium/frontend:0.0.0
docker push gitea.app.home.lab/homedium/frontend:0.0.0
# repeat the same steps for other services
```

The image version currently in used can be found in `kubernetes/environments/dev/kustomization.yaml`

## Configure OIDC Provider

Navigate to `Site Administration` -> `Integrations` -> `Applications`

Fill in the following details:

- Application Name: homedium
- Redirect URI:
  - https://dex.app.home.lab/callback
  - https://app.home.lab/dex/callback

> [!NOTE]
> `dex.app.home.lab` is used for local development, while `app.home.lab/dex` will be used in minikube

Next, copy the `.env.example` file to `.env` and update the following variables:
- Paste the `Client ID` and `Client Secret` into the variables `DEX_GITEA_CLIENT_ID` and `DEX_GITEA_CLIENT_SECRET`, respectively
- Create a random secret string for `DEX_STATIC_CLIENT_SECRET`
- The `LOAD_BALANCER_IP` can be updated later when minikube is up and running

Finally, stop the running services using:

```bash
docker compose stop
```

Uncomment the minikube network line in the compose file, and proceed with the [minikube](Minikube-Setup) setup

