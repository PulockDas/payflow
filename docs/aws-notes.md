# AWS notes (deploying PayFlow)

Format per step: **What** / **Why** / **What broke** / **How I fixed it**

Region: `us-east-1` (N. Virginia). Everything goes here, so nothing is forgotten in another region.

## A0 — Account setup (safe start)
**What**
- Created the AWS account.
- Root user: MFA on (authenticator app). Not used for daily work.
- Budget alert by email (zero-spend / small monthly limit).
- IAM user for daily work (not root), with admin permissions and MFA on.
  (Not IAM Identity Center: that's the multi-person/multi-account option with an access portal URL.)
- Picked one region: `us-east-1`.

**Why**
- Root can do everything and IAM can't restrict it (close account, change payment), so it stays
  locked away behind MFA.
- MFA: a stolen password alone is not enough to log in.
- IAM user instead of root: if its login leaks, it can be disabled or restricted; root can't.
- A budget only WARNS by email (can lag hours). AWS never stops or deletes anything for me:
  the real protection is deleting what I don't use.
- One region: resources left in another region are easy to forget and still cost money.

**What broke** — nothing.

## A1 — AWS CLI
**What**
- Installed AWS CLI v2 (Windows MSI). Check: `aws --version`.
- `aws login --profile payflow`: browser sign-in as my IAM user + MFA. The CLI gets
  TEMPORARY credentials and saves them as profile `payflow` in `C:\Users\<me>\.aws\`
  (outside the repo).
- Check who I am (read-only, free): `aws sts get-caller-identity --profile payflow`
  -> `Arn` must end in `user/<name>`, never `:root`.
- Answered `n` to "Configure AWS skills and the AWS MCP server for your AI coding agent(s)?"
  (would let an AI agent change my AWS account; I run AWS commands myself).

**Why**
- The CLI does what the console does, by typing: repeatable and easy to write down.
  Needed later to push the Docker image (A4).
- `aws login` instead of access keys: no permanent secret on disk, MFA still applies.
- `--profile` = a named, saved login; every command says which login to use.

**What broke** — I was unsure whether I needed an IAM Identity Center user. No: an IAM user
works with `aws login`. (`aws configure sso` is only for Identity Center.)

**Re-login when it expires:** `aws login --profile payflow`
(Commands fail with "Your session has expired" when it's time.)

## A2.1 — Launch the EC2 server, connect with SSH
**What**
- EC2 instance `payflow-server`: Ubuntu Server 24.04 LTS, `t3.small` (2 GB RAM), 20 GiB gp3 disk,
  public IPv4 on.
- Key pair `payflow-key` (.pem), stored in `C:\Users\<me>\.ssh\`, never in the project.
  Locked down for Windows ssh: `icacls <key> /inheritance:r` + `/grant:r "<me>:(R)"`.
- Security group `payflow-sg`: port 22 only from MY IPv4 (`x.x.x.x/32`), port 8080 from anywhere.
- Connect: `ssh -i "$HOME\.ssh\payflow-key.pem" ubuntu@<public-ip>` (user `ubuntu` on Ubuntu AMIs).
- Did it all as my IAM user, not root.

**Why**
- `t3.small`, not `t3.micro`: 1 GB RAM is too little for the Maven build + Spring Boot + Postgres.
- 20 GiB: Docker images and the build need space (default 8 GiB is tight).
- SSH only from my IP: nobody else can even try to log in. 8080 must be open to all
  (browser + Stripe webhooks).
- .pem = my PRIVATE key; AWS keeps only the public key and never a copy of the private one.
  Lose it -> no new SSH logins (an open session stays). Back it up outside the repo.

**What broke**
- `ssh` -> `Connection timed out`. The console's "My IP" had saved my **IPv6** address
  (an IPv6 range), but ssh connects over **IPv4**, so the firewall silently dropped it.
- An existing IPv6 rule can't be edited to IPv4 ("You may not specify an IPv4 CIDR for an
  existing IPv6 CIDR rule").

**How I fixed it**
- Found my IPv4: `(Invoke-RestMethod https://checkip.amazonaws.com).Trim()`.
- Deleted the IPv6 rule, added a new SSH rule with source `<my-ipv4>/32`. Worked at once.
- If my home IP changes later (router restart, VPN): update this rule again.

**Cost / turning it off**
- Running: instance (~$0.02/h) + public IPv4 (~$0.005/h). Disk (~$1.60/month) even when stopped.
- Stop = compute + IP charges stop, disk kept, NEW public IP on next start.
- Terminate = everything deleted, all charges stop.

## A2.2 — Docker, Compose, Git and swap on the server
**What** (all on the server, in bash)
- `sudo apt update && sudo apt upgrade -y`
- `sudo apt install -y docker.io docker-compose-v2 git` (from Ubuntu's own repository)
- `sudo usermod -aG docker ubuntu`, then log out and back in -> `docker` works without `sudo`.
- Check: `docker run --rm hello-world` -> "Hello from Docker!"
- 2 GB swap: `fallocate` + `chmod 600` + `mkswap` + `swapon`, and a line in `/etc/fstab` so it
  survives reboots. `free -h` shows `Swap: 2.0Gi`.
- Result: Docker 29.1, Compose 2.40, Git 2.43; disk 4.6 of 19 GB used.

**Why**
- The server is a bare Ubuntu: no Docker/Compose/Git, like a new laptop.
- `apt` = Ubuntu's package manager (like winget); `sudo` = run as administrator.
- `docker` group = run Docker without sudo. It is root-equivalent (containers can access the
  whole machine): fine on a one-user server.
- Swap = disk used as emergency RAM. Slower, but stops the 2 GB server from crashing during
  the Maven build.

**What broke**
- `ssh ubuntu@<ip>` -> `Permission denied (publickey)`: I forgot `-i <key>`.

**How I fixed it** — always `ssh -i "$HOME\.ssh\payflow-key.pem" ubuntu@<ip>`.

## A2.3 — Code and `.env` on the server, Stripe webhook destination
**What**
- `git clone https://github.com/PulockDas/payflow.git ~/payflow` (public repo, no login needed).
- Stripe dashboard (sandbox) -> Workbench -> Webhooks -> "Create an event destination":
  scope **Your account**, payload **Snapshot**, API version = the SDK's (`Stripe.API_VERSION`,
  here `2026-11-18.endive`), exactly 3 events (`checkout.session.completed`,
  `checkout.session.expired`, `charge.refunded`), type **Webhook endpoint**,
  URL `http://<public-ip>:8080/api/stripe/webhook`. Copied its signing secret (`whsec_...`).
- On the server: `cp .env.example .env`, `nano .env`, `chmod 600 .env`.
  New random DB password (`openssl rand -base64 24`) and admin token (`openssl rand -hex 32`);
  same `sk_test_` key; the destination's `whsec_`; `APP_BASE_URL=http://<public-ip>:8080`.

**Why**
- `.env` is gitignored on purpose, so it never travels through GitHub: created on the server.
- Server values differ from my laptop: Stripe must redirect to the server (`APP_BASE_URL`), and
  there's no `stripe listen` there, so Stripe calls a registered endpoint with its OWN secret.
- New DB password / admin token: never reuse local secrets on a public server.
- Snapshot payload: my webhook code reads the full Session/Charge inside the event
  (Thin would only send an id). Same API version as the SDK -> normal parsing path.
- `chmod 600`: only my user can read the secrets file.

**Things to remember**
- Public IP changes after Stop/Start -> update `APP_BASE_URL` AND the Stripe destination URL.
- Stripe sends sandbox events to every destination: the server will log "No order for Stripe
  session ..., ignoring" for orders made on my laptop. Harmless (M5 design).
- Port 5432 is published by Compose, but the security group doesn't open it: not reachable
  from the internet.
- Check `.env` without showing secrets: `grep -E '^[A-Z_]+=' .env | cut -d= -f1`.

**What broke** — nothing.

## A2.4 — PayFlow running on EC2, first real payment
**What**
- After Stop/Start: new public IP -> updated `APP_BASE_URL` in the server `.env` and the Stripe
  destination URL (Workbench -> Webhooks -> `payflow-ec2` -> edit Endpoint URL; the signing
  secret stays the same).
- `cd ~/payflow && docker compose --profile full up -d --build` (first build: several minutes).
- `docker compose --profile full ps` -> db healthy, app up; `docker compose logs -f app` ->
  "Started PayflowApplication".
- Browser: `http://<public-ip>:8080` -> bought a product with `4242 4242 4242 4242` ->
  success page went PENDING -> **PAID**.

**Why it works**
- Same Compose file as on my laptop; the server builds the image from the cloned code.
- Browser -> EC2:8080 (security group) -> Stripe Checkout -> redirect to `APP_BASE_URL` ->
  Stripe calls the destination URL -> signature checked with the server's `whsec_` -> PAID.
- No `stripe listen` here: Stripe reaches the server directly over the internet.

**Good to know**
- SSH (server login, `.pem` key, never expires) and the AWS CLI (account login, `aws login`,
  expires after hours) are separate logins.
- If an order stays PENDING: Stripe destination -> Event deliveries (200 or failed), and
  `docker compose logs app | grep -E "Received Stripe event|marked PAID"`.
- Stop the app: `docker compose --profile full down` (data kept in the volume).
  Stop paying: stop the instance (Skip OS shutdown unticked).

**What broke** — nothing.

## A4.1 — Push the image to ECR (DONE: `docker push` succeeded)
**Goal:** build the image once on my laptop, store it in ECR (AWS's private Docker registry),
and later let the server PULL it instead of building it (A4.2).

**Done so far**
- Created the ECR repository `payflow` (scan on push on):
  `aws ecr create-repository --repository-name payflow --image-scanning-configuration scanOnPush=true --profile payflow --region us-east-1`
- Registry address: `<acct>.dkr.ecr.us-east-1.amazonaws.com/payflow` (`<acct>` = my account id,
  read with `aws sts get-caller-identity --query Account --output text`).

**Push a new version later** (Docker Desktop running!)
```powershell
aws login --profile payflow
$acct = aws sts get-caller-identity --profile payflow --query Account --output text
$registry = "$acct.dkr.ecr.us-east-1.amazonaws.com"; $repo = "$registry/payflow"
aws ecr get-login-password --profile payflow --region us-east-1 | docker login --username AWS --password-stdin $registry
.\mvnw.cmd test
docker build -t payflow:local .
$tag = git rev-parse --short HEAD
docker tag payflow:local "${repo}:$tag"; docker push "${repo}:$tag"
```

**What broke**
1. `docker login` -> `error saving credentials ... The stub received bad data.`
   The ECR token is too long for the Windows Credential Manager, where Docker Desktop stores
   logins (`"credsStore": "desktop"` in `%USERPROFILE%\.docker\config.json`).
2. After deleting the `credsStore` line: same error. With `"auths": {}` empty, Docker falls back
   to the Windows store automatically.
3. `.\mvnw.cmd test` -> 14 errors, "Could not find a valid Docker environment":
   Docker Desktop wasn't running.

**How I fixed it**
- Removed `"credsStore": "desktop"` and added the registry to `auths` in `config.json`:
  `"auths": { "<acct>.dkr.ecr.us-east-1.amazonaws.com": {} }` -> `Login Succeeded`, push worked.
  Trade-off: the token is stored in config.json unencrypted, but it expires after 12 h and the
  file is outside the repo. Plan B: AWS's ECR credential helper.
- Start Docker Desktop before tests, `docker login`, build and push.

**Cost:** ECR storage ~$0.10/GB-month (image is a few hundred MB). Push into AWS and pull to EC2
in the same region are free. Turn off: delete the image/repository (A7).

## A4.2 — Server pulls the image from ECR with an IAM role (DONE)
**Goal:** EC2 pulls the image from ECR and runs it without building, with no AWS keys on the server.

### Step 1: create the role (done)
**What**
- IAM console -> Roles -> Create role: AWS service / EC2, policy
  `AmazonEC2ContainerRegistryPullOnly`, name `payflow-ec2-role`.
- Checked (read-only): `aws iam get-role`, `aws iam list-attached-role-policies`,
  `aws iam list-instance-profiles-for-role` (all with `--role-name payflow-ec2-role --profile payflow`).

**Why**
- Trust policy = WHO may assume the role (`ec2.amazonaws.com`). Permissions policy = WHAT the
  role may do (only pull from ECR).
- Role instead of access keys: temporary credentials, renewed by AWS, nothing to paste or store.
- PullOnly = least privilege: a hacked server can't push a bad image.
- Instance profile = the wrapper EC2 needs to hold a role (the console creates it, same name).

**What broke** — nothing. **Cost:** IAM is free.

### Step 2: attach the role to the server (done)
**What** (PowerShell; every command also has `--profile payflow --region us-east-1`)
- `$id = aws ec2 describe-instances --filters "Name=tag:Name,Values=payflow-server" --query "Reservations[].Instances[].InstanceId" --output text`
- `aws ec2 associate-iam-instance-profile --instance-id $id --iam-instance-profile Name=payflow-ec2-role`
- Checked with `describe-instances`: `running`, and the ARN ends in `instance-profile/payflow-ec2-role`.
- Console alternative: EC2 -> Instances -> Actions -> Security -> Modify IAM role.

**Why**
- A role that trusts EC2 does nothing until it's attached; each instance needs it attached.
- The server gets temporary credentials from the instance metadata service (`169.254.169.254`,
  reachable only from inside the instance). AWS renews them automatically.

**What broke** — nothing, but the server was already running (and costing money) before I
"started" it. Check the state after each session; stop with `aws ec2 stop-instances --instance-ids $id`.

### Step 3: the server proves its identity (done)
**What** (on the server)
- `sudo snap install aws-cli --classic` (Ubuntu 24.04's `apt` doesn't offer the AWS CLI).
- `aws sts get-caller-identity --region us-east-1` -> `assumed-role/payflow-ec2-role/i-...`,
  without `aws login` or keys.
- `aws s3 ls` -> `AccessDenied`, as expected.

**Why**
- `assumed-role/...` = the instance assumed the role; on my laptop I log in as `user/<name>`.
- `AccessDenied` proves least privilege: this role can't touch the rest of my AWS account.
  It does NOT protect what's on the server itself (`.env`, database).

**What broke** — nothing.

### Step 4: Compose can run the ECR image (done)
**What** — added to `app`: `image: ${PAYFLOW_IMAGE:-payflow:local}` (kept `build: .`).

**Why** — the server sets `PAYFLOW_IMAGE` in `.env` and pulls; on my laptop it's unset, so
Compose builds `payflow:local` as before.

**What broke** — nothing. Checked with `docker compose --profile full config --images`.

### Step 5: pull and run on the server (done)
**What**
- Started the instance -> new public IP -> updated `APP_BASE_URL` and the Stripe destination URL.
- On the server: `git pull`, added `PAYFLOW_IMAGE=<acct>.dkr.ecr.us-east-1.amazonaws.com/payflow:3b286bc`
  to `.env`, then:
```bash
registry="$(aws sts get-caller-identity --query Account --output text --region us-east-1).dkr.ecr.us-east-1.amazonaws.com"
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin "$registry"
docker compose --profile full pull app
docker compose --profile full up -d --no-build
docker compose --profile full ps      # IMAGE column = the ECR address
```
- Test payment -> **PAID**.
- Proof from AWS (read-only): `aws cloudtrail lookup-events --lookup-attributes
  AttributeKey=EventName,AttributeValue=BatchGetImage` shows the pull was made by the
  instance id (the role), not by my IAM user.

**Why**
- No new push needed: the app code hadn't changed since image `3b286bc`.
- `--no-build`: the server only runs images, it never compiles.
- Deploy or roll back = change the tag in `PAYFLOW_IMAGE`, then `pull` + `up -d --no-build`.
- The Docker login lasts 12 h: run the login line again before a later pull.

**What broke** — `ssh ubuntu@$32.200...` -> "Could not resolve hostname".

**How I fixed it** — PowerShell read `$32` as an (empty) variable. Use `ubuntu@$ip`, or the IP without `$`.
