Go Orchids Deployment Notes
===========================

This document describes the public, non-secret parts of the Go Orchids
deployment. Keep credentials, vault passwords, AWS keys, DNS account
access, and destructive maintenance runbooks outside this public
repository.

Architecture
------------

The deployed stack is Docker Compose:

* `goorchids`: Django served by Gunicorn
* `worker`: RQ worker for background jobs
* `postgres`: PostgreSQL database
* `solr`: Solr search index
* `redis`: Redis for background jobs
* `httpserver`: Traefik reverse proxy in staging and production overlays

Base services are defined in `docker-compose.yml`.

Deployment overlays:

* `docker-compose.staging.yml`: Traefik, HTTPS, Gunicorn, AWS-backed media
* `docker-compose.production.yml`: production host routing override

Ansible playbooks:

* `ansible/development.yml`: development host bootstrap and deploy
* `ansible/production.yml`: staging and production bootstrap and deploy

Inventory and public host settings:

* `ansible/inventory`
* `ansible/host_vars/development.yml`
* `ansible/host_vars/staging.yml`
* `ansible/host_vars/production.yml`

Required private material
-------------------------

A deployer needs access to the private operational materials for the
environment:

* SSH access to the target host
* Ansible vault password
* AWS access key and secret key for the relevant S3 bucket
* `GOBOTANY_DJANGO_SECRET_KEY`
* DNS provider access for hostname changes
* Any private runbook for database import/export and media cleanup

The application secrets are stored in Ansible Vault files and are loaded
by the deployment playbooks:

* `ansible/development.yml` loads `ansible/vars/vault.yml`
* `ansible/production.yml` loads `ansible/vars/vault_production.yml`

Do not add plaintext secret values to this repository.

Environment variables
---------------------

The deployment playbooks write a `.env` file on the target host at
`/home/goorchids/goorchids-app/.env`. The Compose stack reads these
variables from that file:

* `COMPOSE_FILE`: compose files to combine
* `SERVER_NAME`: primary hostname
* `WWW_SERVER_NAME`: production `www` hostname
* `AWS_ACCESS_KEY_ID`: S3 access key from Ansible Vault
* `AWS_SECRET_ACCESS_KEY`: S3 secret key from Ansible Vault
* `AWS_STORAGE_BUCKET_NAME`: S3 bucket for media/static files
* `GOBOTANY_DJANGO_SECRET_KEY`: Django secret key from Ansible Vault
* `LETSENCRYPT_EMAIL`: optional Traefik ACME contact email

Staging currently uses:

    COMPOSE_FILE=./docker-compose.yml:./docker-compose.staging.yml

Production currently uses:

    COMPOSE_FILE=./docker-compose.yml:./docker-compose.staging.yml:./docker-compose.production.yml

DNS and SSL
-----------

Traefik terminates HTTPS and requests certificates from Let's Encrypt
using the TLS challenge configured in `docker-compose.staging.yml`.

Before deploying a new public hostname:

1. Point DNS for `SERVER_NAME` to the target host.
2. For production, point `WWW_SERVER_NAME` to the same host.
3. Confirm ports 80 and 443 are open to the public internet.
4. Start the Compose stack and check Traefik logs.

Useful commands on the server:

    docker compose logs -f httpserver
    docker compose ps

Deploy with Ansible
-------------------

Install the Ansible dependencies locally with
[uv](https://docs.astral.sh/uv/). ansible-core 2.22 needs Python 3.13 or
newer on your machine; uv downloads it if needed. Keep the virtualenv
outside the repository:

    uv venv -p 3.14 ~/.venvs/goorchids-ansible
    uv pip install -p ~/.venvs/goorchids-ansible -r ansible/requirements.txt
    source ~/.venvs/goorchids-ansible/bin/activate

`ansible/requirements.txt` is generated from `ansible/requirements.in`. To
change or upgrade the Ansible dependencies, edit the `.in` file and run,
from `ansible/`:

    uv pip compile --python-version 3.13 --upgrade requirements.in -o requirements.txt

Run Ansible from the `ansible/` directory so `ansible.cfg` is loaded and
the inventory and vault password file paths resolve as expected:

    cd ansible

Deploy the branch currently checked out on your workstation. The
playbooks determine the current branch with `git rev-parse --abbrev-ref
HEAD` and clone that branch on the server.

Deploy to staging:

    ansible-playbook production.yml --limit staging

Deploy to production:

    ansible-playbook production.yml --limit production

The playbook installs Docker, creates the deployment user, clones the
repository, loads secrets from Ansible Vault, writes the target server
`.env`, and runs:

    docker compose up -d

Docker version and log rotation
-------------------------------

The playbooks install pinned Docker package versions, set in
`ansible/group_vars/all.yml`, and put them on apt hold, so a system
`apt upgrade` leaves Docker alone. To upgrade Docker, bump the versions
there, run the playbook against staging, check Traefik and the site, then
run it against production.

The playbooks also install `/etc/logrotate.d/goorchids-traefik`, which
rotates `var/log/traefik.log` daily (or when it exceeds 100 MB when
logrotate runs) and keeps 14 compressed copies, and
`/etc/systemd/journald.conf.d/50-size.conf`, which caps the systemd
journal at 500 MB.

Upgrading Ubuntu
----------------

The services run in containers and keep their data in Docker volumes, so
an Ubuntu release upgrade does not change them. The playbooks add the
Docker apt repository for the host's current release, with the key in
`/etc/apt/keyrings/docker.asc`, and install the pinned Docker versions
built for that release.

`do-release-upgrade` moves one LTS at a time (22.04 -> 24.04 -> 26.04).
Do staging first, then production. On each host:

1. Take a database dump (see below) and an EC2 snapshot or AMI.
2. Run only the playbook's Docker tasks against the host, so the Docker
   repository uses the keyring format that newer apt requires (from
   `ansible/`, with `--limit staging` or `--limit production`):

       ansible-playbook production.yml --limit staging --tags docker

3. Bring the current release up to date. Keep the Docker holds: without
   them `full-upgrade` would also upgrade Docker.

       sudo apt update && sudo apt full-upgrade
       sudo reboot

   `full-upgrade` also keeps back *phased updates*, which Ubuntu rolls
   out to a growing share of machines over several days, and
   `do-release-upgrade` may count them as pending updates. After the
   reboot, list what is still upgradable, apart from Docker, and install
   it explicitly. For example, on production in December 2026:

       apt list --upgradable
       sudo apt install --only-upgrade tmux landscape-common

4. `do-release-upgrade` refuses to start while the held Docker packages
   have newer versions in Docker's repository. Set that repository aside
   (the Docker tasks write a new one for the next release):

       sudo mv /etc/apt/sources.list.d/docker.sources /root/
       sudo apt update

   Then, inside `tmux`, run `sudo do-release-upgrade`. Docker does not
   change during the upgrade. When it asks
   about modified configuration files, keep the local version. If it
   offers to remove obsolete packages, view the list (`d`) and answer no
   if any Docker package is on it. Reboot when it finishes.
5. Run the Docker tasks against the host again. They re-enable the Docker
   repository for the new release, install the pinned Docker versions
   built for it and hold them again.
6. Check `docker compose ps`, the Traefik log, the site and search.
7. Repeat steps 3 to 6 for the next LTS.

Manual deploy commands
----------------------

If you are already on a server in `/home/goorchids/goorchids-app`, common
manual checks are:

    git status
    git pull
    docker compose pull
    docker compose build goorchids
    docker compose up -d
    docker compose ps

Run migrations when application changes include database migrations:

    docker compose exec goorchids python manage.py migrate

Rebuild the Solr index after data imports, dump restores, or search
schema changes:

    docker compose exec goorchids python manage.py rebuild_index --noinput

Check the site:

    docker compose logs -f goorchids
    docker compose logs -f worker
    docker compose logs -f httpserver

Database backup and restore
---------------------------

Create a PostgreSQL custom-format dump on the server:

    docker compose exec -T postgres pg_dump -Fc -U postgres gobotany > goorchids-$(date +%Y%m%d).dump

Before restoring over an existing environment, confirm:

* which environment is the source of truth
* whether staging and production data are expected to match
* whether media cleanup or S3 audits depend on the database state
* that a fresh backup exists

Restore into an environment only after following the private operational
runbook for that environment.

S3 media
--------

The database stores references to content images. Deleting a
`ContentImage` record removes the database reference but does not
automatically delete the S3 object.

Do not delete S3 objects unless the private project runbook confirms that
the database and S3 bucket are in sync and the keys are safe to remove.
Any S3 cleanup should start with a read-only comparison of database image
references against bucket keys.

Post-deploy checklist
---------------------

After a deployment:

1. Confirm all containers are running:

       docker compose ps

2. Confirm the homepage responds.
3. Confirm the admin login page responds.
4. Check application, worker, and Traefik logs.
5. Run migrations if required by the release.
6. Rebuild the Solr index if data or search configuration changed.
7. Smoke test image pages and search.

Troubleshooting
---------------

If the site returns 502 or 503, check the app and Traefik logs:

    docker compose logs --tail=200 goorchids
    docker compose logs --tail=200 httpserver

If search fails, check Solr and rebuild the index:

    docker compose logs --tail=200 solr
    docker compose exec goorchids python manage.py rebuild_index --noinput

If background jobs fail, check Redis and the worker:

    docker compose logs --tail=200 redis
    docker compose logs --tail=200 worker

If S3 media fails, confirm the environment has the expected AWS variables
and that the IAM user has access to the configured bucket.
