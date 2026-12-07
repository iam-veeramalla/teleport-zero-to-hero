# Day 2: Deploy Teleport on GCP and secure access to servers, applications and databases

In this day we will:
1. Set up a Teleport cluster on a GCP virtual machine with a trusted HTTPS certificate
2. Enroll a Linux server and connect to it without any SSH keys
3. Publish a private web application (Grafana) through Teleport without exposing it to the internet
4. Secure a Cloud SQL PostgreSQL database with no passwords at all

Note: replace `teleport-516508` with your own GCP project id, and `<EXTERNAL_IP>` with the IP printed when you create the cluster VM.

## Part 1: Install the Teleport cluster on a GCP VM

Project: `teleport-516508`. All commands run from your Mac.

### 1. Create VM
**Why:** Teleport needs a machine to run on - this VM becomes the "cluster": the single front door all users and servers connect to. e2-small is enough for a demo; the `teleport` tag is what the firewall rule (next step) targets.
```bash
gcloud compute instances create teleport-cluster \
  --project=teleport-516508 --zone=us-east1-b \
  --machine-type=e2-small \
  --image-family=ubuntu-2404-lts-amd64 --image-project=ubuntu-os-cloud \
  --boot-disk-size=20GB --tags=teleport
```
Note the EXTERNAL_IP it prints. Used everywhere below.
```bash
export EXTERNAL_IP=<paste it>
```

### 2. Open port 443 (skip if rule already exists)
**Why:** 443 is the ONLY port we ever open in this whole series. Browsers, `tsh`, and every enrolled server all talk to the cluster through it.
```bash
gcloud compute firewall-rules create allow-teleport-web \
  --project=teleport-516508 --allow=tcp:443 --target-tags=teleport
```

### 3. Install Teleport (community edition)
**Why:** get a shell on the new VM, then install the Teleport binary (`oss` = free community edition; same binary later acts as cluster or agent depending on config).
```bash
gcloud compute ssh teleport-cluster --project=teleport-516508 --zone=us-east1-b
```
Then on the VM:
```bash
curl -fsSL https://cdn.teleport.dev/install.sh | bash -s "18.11.14" "oss"
teleport version
```

### 4. Configure + start
**Why:** generate `/etc/teleport.yaml` and boot the cluster. `nip.io` turns the raw IP into a DNS name for free (`teleport.<IP>.nip.io` resolves to `<IP>`); `--acme` makes Teleport fetch a real Let's Encrypt certificate for that name automatically - no browser warnings, ever. Needs 443 open + DNS resolving, both done above.
```bash
sudo teleport configure -o file \
  --cluster-name=teleport.<EXTERNAL_IP>.nip.io \
  --public-addr=teleport.<EXTERNAL_IP>.nip.io:443 \
  --acme --acme-email=abhishekveeramalla@gmail.com

sudo systemctl enable --now teleport
```

### 5. Verify (from Mac)
**Why:** proves the cluster is reachable from the internet with a trusted certificate before we build anything on top.
```bash
curl https://teleport.<EXTERNAL_IP>.nip.io/webapi/ping
```
JSON response + no cert warning = good. Web UI: https://teleport.<EXTERNAL_IP>.nip.io

### 6. Admin user
**Why:** create the first human account. `editor` = may change cluster config, `access` = may connect to resources, `auditor` = may read audit logs/recordings.
```bash
sudo tctl users add teleport-admin --roles=editor,access,auditor
```
Open the printed invite link to set password + 2FA.

### Next: enroll a server
Web UI then Enroll New Resource then Ubuntu then run the generated script on the target VM
(target only needs outbound internet; no firewall/ports needed on it).

## Part 2: Securely connect to a Linux machine

Goal: enroll a GCP VM into Teleport, then connect without SSH keys - first as admin, then as a restricted dev user.

### 1. Create the target VM
**Why:** this is the machine we'll protect - a stand-in for any production server. Note what's missing: no open ports, no SSH key setup. The Teleport agent dials OUT to the proxy, so the VM can stay completely closed.
```bash
gcloud compute instances create demo-server \
  --project=teleport-516508 --zone=us-east1-b \
  --machine-type=e2-micro \
  --image-family=ubuntu-2404-lts-amd64 --image-project=ubuntu-os-cloud \
  --boot-disk-size=10GB
```

**Why:** create a weak OS account for the developer. It has no sudo group - whatever Teleport role we build later, the OS itself also limits this user. Two independent layers of least privilege.
```bash
gcloud compute ssh demo-server --project=teleport-516508 --zone=us-east1-b \
  --command='sudo useradd -m -s /bin/bash dev'
```

### 2. Enroll the VM (web UI wizard)
**Why:** enrollment installs the Teleport agent on the VM and joins it to the cluster using a one-time token embedded in the generated script. After this, the VM appears as a resource and all access flows through Teleport.
1. Web UI (as teleport-admin) then **Enroll New Resource** then **Ubuntu 24.04**
2. Copy the generated `sudo bash -c "$(curl ...install-node.sh)"` command
3. SSH into the VM: `gcloud compute ssh demo-server --project=teleport-516508 --zone=us-east1-b` and paste it
4. Wait - wizard shows "successfully detected your new Teleport instance"

### 3. Test as admin
**Why:** prove keyless SSH works end to end. `tsh login` gets you a short-lived certificate (no key files); `tsh ssh` rides through the proxy and the agent's reverse tunnel - port 22 is never used.
- In the wizard: OS user `ubuntu` then **Connect** (in-browser terminal), or from your machine:
```bash
tsh login --proxy=teleport.<EXTERNAL_IP>.nip.io --user=teleport-admin
tsh ls
tsh ssh ubuntu@demo-server
sudo whoami   # root - admin login is privileged
```

### 4. Dev role + user (on teleport-cluster VM)
**Why:** define WHAT a developer may do before WHO exists. This role says: may SSH only as OS user `dev` (`logins`), on any node (`node_labels`). Teleport rejects anything else before the server even sees the attempt.
```yaml
# /tmp/dev-access.yaml
kind: role
version: v7
metadata:
  name: dev-access
spec:
  allow:
    logins: ["dev"]
    node_labels:
      "*": "*"
```
**Why:** load the role into the cluster, then create a user that holds only that role.
```bash
sudo tctl create -f /tmp/dev-access.yaml
sudo tctl users add dev-user --roles=dev-access --logins=dev
```
Open the invite link then set password + 2FA for dev-user.

### 5. Test as dev
**Why:** demonstrate RBAC enforcement - the same cluster, different user, different limits. Each denial here is the product working.
```bash
tsh logout
tsh login --proxy=teleport.<EXTERNAL_IP>.nip.io --user=dev-user
tsh ls                        # sees demo-server
tsh ssh dev@demo-server       # works - keyless
sudo whoami                   # fails - dev has no sudo
exit
tsh ssh ubuntu@demo-server    # DENIED - role only allows login "dev"
```
Audit: Web UI then **Audit then Session Recordings** - replay both sessions.

## Part 3: Securely access an application

Goal: expose a private web app (Grafana) through Teleport - no public IP, no open ports, login via Teleport identity, full audit.

### 1. Run a private app on demo-server
**Why:** stand up an app that is deliberately unreachable - bound to 127.0.0.1, so only processes on this VM can talk to it. This is the "internal dashboard" every company has. Teleport will publish it without exposing it.
```bash
gcloud compute ssh demo-server --project=teleport-516508 --zone=us-east1-b
# on the VM:
sudo apt install -y docker.io
sudo docker run -d --name grafana --restart unless-stopped -p 127.0.0.1:3000:3000 grafana/grafana
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/login   # 200 (takes ~1 min to start)
```
Prove the isolation on camera: `curl http://<demo-server-ip>:3000` from your Mac fails.

### 2. Re-join the agent with the app role
**Why:** the agent's identity certificate lists what it's ALLOWED to serve. It enrolled with a Node-only token, so it may serve SSH but not apps (logs would show: "Instance identity does not include required system role, must re-join with a provision token"). A fresh token with both roles fixes its identity.

On teleport-cluster VM:
```bash
sudo tctl tokens add --type=node,app --ttl=1h --format=text
```
On demo-server, put that token into `/etc/teleport.yaml` under `teleport.join_params.token_name`,
replacing the old one. (Restart comes in the next step.)

### 3. Add app_service to the agent
**Why:** tell the agent "you also forward this app". `uri` = where the app lives locally; `public_addr` = the hostname users will visit; the label is what roles will match against.
On demo-server, edit `/etc/teleport.yaml`, add:
```yaml
app_service:
  enabled: true
  apps:
    - name: grafana
      uri: http://localhost:3000
      public_addr: grafana.teleport.<EXTERNAL_IP>.nip.io
      labels:
        env: demo
```
**Why:** restart so the agent re-joins with the new token AND starts the app service.
```bash
sudo systemctl restart teleport
```
App appears in Web UI then Resources (type: Application). Verify on teleport-cluster: `sudo tctl apps ls`.

### 4. Test as admin
**Why:** the app now has a public URL - but Teleport authentication sits in front of it. Private app, safely published.
Open https://grafana.teleport.<EXTERNAL_IP>.nip.io - Teleport auth first, then Grafana.
(First visit may take a few seconds - Teleport fetches a Let's Encrypt cert for the app hostname. nip.io resolves the subdomain automatically.)

### 5. Grant dev access to the app
**Why:** roles gate apps by label. Adding `app_labels: env: demo` lets dev-user see and open any app carrying that label - and nothing else.
On teleport-cluster VM:
```bash
sudo tctl edit role/dev-access
```
```yaml
spec:
  allow:
    logins: ["dev"]
    node_labels:
      "*": "*"
    app_labels:
      env: demo
```

### 6. Test as dev
**Why:** same RBAC story as SSH, now for HTTP.
- Login to Web UI as dev-user then Grafana visible then opens fine.
- RBAC proof: register a second app with label `env: prod` (same pattern as step 2) - dev-user cannot see it; teleport-admin can.
- Audit then app sessions logged per request.

Notes:
- Agent dials OUT - app server still needs zero inbound ports.
- Teleport sends a signed JWT header (`teleport-jwt-assertion`) to the app; Grafana can be configured for JWT auth = passwordless login with Teleport identity.

## Part 4: Securely access a database (Cloud SQL PostgreSQL)

Goal: managed Cloud SQL Postgres, zero passwords, firewalled to a single caller - all user access through Teleport with RBAC and per-query audit.

How it works: the Database Service runs on the **teleport-cluster VM** (demo-server is not involved). Two service accounts split the work - SA#1 `teleport-db-service` is the transport identity (opens TLS connections to the instance), SA#2 `cloudsql-user` is the Postgres user (exists inside the DB, logs in with short-lived IAM tokens that SA#1 is allowed to mint for it). Nothing long-lived is stored anywhere.

### 1. Enable required APIs
**Why:** both are off by default in a GCP project. `sqladmin` = the Cloud SQL API itself (instance creation fails without it; also how the Database Service downloads certs). `iamcredentials` = the impersonation API - how SA#1 mints login tokens for SA#2 (connections fail without it).
```bash
gcloud services enable sqladmin.googleapis.com iamcredentials.googleapis.com \
  --project=teleport-516508
```

### 2. Create the instance (~10 min)
**Why:** the managed database we're going to protect. `cloudsql.iam_authentication=on` is the heart of the setup: logins happen with Google IAM tokens, passwords are out of the picture entirely. `--edition=enterprise` is required because the default edition (Enterprise Plus) rejects the small db-f1-micro tier.
```bash
gcloud sql instances create demo-db \
  --project=teleport-516508 --region=us-east1 \
  --database-version=POSTGRES_16 --edition=enterprise --tier=db-f1-micro \
  --database-flags=cloudsql.iam_authentication=on
```

### 3. Service accounts (two) + binding
**Why SA#1:** the Database Service needs a cloud identity to even reach the instance - download its CA and fetch an ephemeral TLS client cert per connection. `roles/cloudsql.client` grants exactly those two API calls, nothing more. This identity never appears inside Postgres.
```bash
gcloud iam service-accounts create teleport-db-service --project=teleport-516508
gcloud projects add-iam-policy-binding teleport-516508 \
  --member=serviceAccount:teleport-db-service@teleport-516508.iam.gserviceaccount.com \
  --role=roles/cloudsql.client
```
**Why SA#2:** with IAM auth, the Postgres user IS a Google identity - this one. `roles/cloudsql.instanceUser` carries the single permission the login check verifies. It runs nowhere; it's purely a name with permissions.
```bash
gcloud iam service-accounts create cloudsql-user --project=teleport-516508
gcloud projects add-iam-policy-binding teleport-516508 \
  --member=serviceAccount:cloudsql-user@teleport-516508.iam.gserviceaccount.com \
  --role=roles/cloudsql.instanceUser
```
**Why the binding:** at login time the Database Service (running as SA#1) must present a token that represents SA#2. This grant says: SA#1 may mint tokens FOR SA#2. Without it, Google refuses and the connection dies.
```bash
gcloud iam service-accounts add-iam-policy-binding \
  cloudsql-user@teleport-516508.iam.gserviceaccount.com --project=teleport-516508 \
  --member=serviceAccount:teleport-db-service@teleport-516508.iam.gserviceaccount.com \
  --role=roles/iam.serviceAccountTokenCreator
```

### 4. Register SA#2 as a database user
**Why:** step 2 enabled IAM logins; this creates the actual user row inside Postgres (like `CREATE USER`, but IAM-backed). Postgres username = `cloudsql-user@teleport-516508.iam` - the `.gserviceaccount.com` suffix is dropped, Cloud SQL convention.
```bash
gcloud sql users create cloudsql-user@teleport-516508.iam \
  --instance=demo-db --project=teleport-516508 \
  --type=cloud_iam_service_account
```

### 5. Make the cluster IP static, THEN attach SA#1 to the cluster VM
**Why static IP first:** attaching a service account requires a VM stop/start, and a restart normally hands out a NEW external IP - which would break the whole cluster (the nip.io name, the certificate, and the permanent cluster name are all built on the IP). Promoting the current IP to static freezes it through the restart. Do not skip this.
```bash
gcloud compute addresses create teleport-ip --project=teleport-516508 --region=us-east1 \
  --addresses=<EXTERNAL_IP>
```
**Why attach:** this is how the Database Service gets SA#1's credentials with zero key files - any process on the VM can ask the metadata server for tokens of the attached account. `--scopes=cloud-platform` lets IAM roles (not VM scopes) decide the limits.
```bash
gcloud compute instances stop teleport-cluster --project=teleport-516508 --zone=us-east1-b
gcloud compute instances set-service-account teleport-cluster \
  --project=teleport-516508 --zone=us-east1-b \
  --service-account=teleport-db-service@teleport-516508.iam.gserviceaccount.com \
  --scopes=cloud-platform
gcloud compute instances start teleport-cluster --project=teleport-516508 --zone=us-east1-b
```
Verify the cluster came back on the same address: `curl https://teleport.<EXTERNAL_IP>.nip.io/webapi/ping`

### 6. Firewall the DB to the cluster VM only
**Why:** complete the "users have no path to the database" guarantee at the network layer. Only the VM running the Database Service may even open a TCP connection; everyone else must go through Teleport because there is no other door.
```bash
gcloud sql instances patch demo-db --project=teleport-516508 \
  --authorized-networks=<EXTERNAL_IP>/32
```

### 7. Add db_service to the cluster's Teleport
**Why:** register the database with Teleport. The `gcp:` stanza (project + instance id) switches the Database Service into Cloud SQL mode - ephemeral certs + IAM tokens instead of plain Postgres auth. The label is what roles match against.

Get the DB IP first:
```bash
gcloud sql instances describe demo-db --project=teleport-516508 \
  --format='value(ipAddresses[0].ipAddress)'
```
On teleport-cluster, add to `/etc/teleport.yaml`:
```yaml
db_service:
  enabled: true
  databases:
    - name: demo-db
      protocol: postgres
      uri: <DB_PUBLIC_IP>:5432
      gcp:
        project_id: teleport-516508
        instance_id: demo-db
      static_labels:
        env: demo
```
**Why restart:** load the new config; the database should then be visible as a cluster resource.
```bash
sudo systemctl restart teleport
sudo tctl db ls   # demo-db appears
```
(No join token needed - the auth service hosts the Database Service directly.)

### 8. Test as admin
**Why the traits command:** roles say which db users/names a person MAY use, but the admin's built-in `access` role reads those from user traits - which `tctl users add` never set. This fills them in (`*` = anything).
```bash
sudo tctl users update teleport-admin --set-db-users='*' --set-db-names='*'
```
**Why the test:** first end-to-end proof - Teleport auth then RBAC check then IAM token then Cloud SQL, no password at any step.
Web UI then Resources then demo-db then **Connect** then user `cloudsql-user@teleport-516508.iam`,
database `postgres` then in-browser SQL terminal. Run `select current_user;`
(CLI alternative: `tsh db connect --db-user=cloudsql-user@teleport-516508.iam --db-name=postgres demo-db` - needs `brew install libpq`.)

### 9. Grant dev access
**Why:** same pattern as SSH and apps - three role fields answer three questions: which databases (`db_labels`), as which Postgres user (`db_users`), to which schema (`db_names`).
`sudo tctl edit role/dev-access`, under `spec.allow` add:
```yaml
    db_labels:
      env: demo
    db_names: ["postgres"]
    db_users: ["cloudsql-user@teleport-516508.iam"]
```

### 10. Test as dev
**Why:** prove the restricted path works and the audit trail carries the human's name - queries are logged as dev-user, even though Postgres sees `cloudsql-user@...`.
Login to Web UI as dev-user then demo-db visible then Connect then same query works.
RBAC proof: any other db user is DENIED. Audit then every query logged under the Teleport username.

Notes:
- Per connection the Database Service fetches: an ephemeral TLS client cert (as SA#1) + a ~1h IAM token (for SA#2) presented in the password field. Everything expires; nothing stored.
- Chain: user -> Teleport proxy -> Database Service (cluster VM) -> Cloud SQL.
- demo-server plays no role in this section.
