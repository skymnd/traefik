# Traefik in a homelab

This repo is my personal configuration for using traefik
on my homelab.
Traefik is a reverse-proxy and the
[traefik docs](https://doc.traefik.io/traefik/) are 
pretty good and can explain a bit more about what that
means.
This traefik instance is currently not internet-facing
and is deployed using the service in the `docker-compose.yml`
file.

## Let's Encrypt

This configuration will use traefik's acme to get
HTTPS on the local network. Once acme has been setup,
before being able to access services with the new domain,
you still need to update your DNS to point the domain
name to the traefik instance.

## Automated deployment

The Gitea Actions workflow in `.gitea/workflows/deploy.yml` runs once per week
and can also be started manually. It calls the reusable workflow and
playbook in the central `ansible` repository. The playbook connects to the
VM over SSH, applies package upgrades, updates this repository,
pulls and starts the Compose services, checks Traefik's `/ping` endpoint, then
prunes unused Docker images.

Configure these Gitea repository secrets:

- `SSH_PRIVATE_KEY`: private key authorized to SSH to the VM.
- `SSH_PRIVATE_KEY_PASSPHRASE`: passphrase for the private key, if it is encrypted.
- `DEPLOY_KNOWN_HOSTS`: the VM's verified `known_hosts` entry.

Configure these Gitea repository variables:

- `DEPLOY_HOST`: VM hostname or IP address.
- `DEPLOY_REPOSITORY`: optional Git clone URL override. By default the workflow
  builds the Gitea URL using `HOMELAB_DOMAIN` from `/home/md/traefik/.env`.

The central playbook connects as `deploy`, uses `/home/md/traefik`, and deploys
`main`. It reads `HOMELAB_DOMAIN` from `/home/md/traefik/.env`, waits 45 seconds
after starting Compose, then polls
`https://traefik.<HOMELAB_DOMAIN>/ping`. The Compose configuration enables
Traefik's built-in ping endpoint. The workflow asks the playbook to capture
only the `traefik` Compose service for rollback.

Before automated deployments, run the setup script on the VM with the
deployment directory so it is owned by `deploy`, for example:
`sudo ./setup-deploy-user.sh /path/to/gitea-deploy.pub /home/md/traefik`.

On a failed deployment or health check, the playbook checks out the previous
Git revision and starts the previously running containers using their captured
image IDs. Unused images are pruned only after all health checks succeed. This
protects the running container versions during rollback, while persistent data
changes made by an application remain the application's responsibility.

## File Provider

A cool feature of traefik is that by using tags it can
automatically discover containers using the "docker
provider".
However, although I have set up a lot of services
through docker, I have set them up on individual VMs
so they can't share the same docker network.
Because of this, I am making heavy use of the "file
provider" instead; the config for which can be found in the
`dynamic/` directory, with one file corresponding to
one service.

## Environment variables

I have included template files for the environment
variables, which should be fairly self-explanatory,
but if hosting all these services on a common
docker network, you shouldn't need the IP env vars.
