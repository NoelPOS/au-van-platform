# Deploying the AWS demo

How the owner puts the demo topology in `infra/` up for an evidence session,
checks it, records it, and takes it down again.

**Every step here belongs to the owner.** The owner runs `terraform apply` and
`terraform destroy`. An agent may run an `aws` command only when the owner
approves that exact command at the permission prompt. No agent ever creates,
fills or reads a secret value, prompt or not
([ADR-012](adr/012-deployed-secret-delivery.md)). Never paste a value from the
table below into a chat.

## Secrets contract

| Value | Lives in | Created by | What it is for |
|---|---|---|---|
| AWS sign-in | An `aws login --profile auvan` session as the IAM user `noel-admin`, with MFA, region `ap-southeast-1` | Owner | Every `terraform` and `aws` command. Never the root user, and never long-lived access keys |
| `JWT_SECRET` | SSM SecureString `/au-van/demo/jwt-secret` | Owner, before the first demo apply | Signs every AU-Van access token ([ADR-005](adr/005-line-identity-exchange-and-short-lived-jwt.md)) |
| `LINE_CHANNEL_ACCESS_TOKEN` | SSM SecureString `/au-van/demo/line-channel-access-token` | Owner, before the first demo apply | Pushes LINE notifications. A **Messaging API** channel's long-lived token, from a channel under the **same provider** as the Login channel, or every push fails with an unknown-user `404` |
| `POSTGRES_PASSWORD` | RDS-managed secret in Secrets Manager | RDS, during the demo apply | The API's database login. No person, tfvars file or Terraform state ever holds it |
| `LINE_CHANNEL_ID` | `line_channel_id` in the gitignored `infra/demo/terraform.tfvars`, passed to the task as plain environment | Owner | The **Login** channel id the API checks id tokens against. An identifier, not a secret |
| `VITE_LIFF_ID` | Build-time environment of `npm run build`, inlined into the bundle | Owner | The LIFF app id the SDK needs before any network call. Public |
| `VITE_LINE_OA_ID` | Build-time environment of `npm run build`, inlined into the bundle | Owner | The Official Account's basic ID (`@…`), for the student app's "Add AU-Van on LINE" prompt. Public. Empty hides the prompt |
| `VITE_PROMPTPAY_ID`, `VITE_PROMPTPAY_NAME` | Build-time environment of `npm run build`, inlined into the bundle | Owner | The PromptPay mobile number or ID students pay, and the account name shown beside the QR. Public, since the QR carries them. Empty shows a sample QR that pays no one |
| `VITE_DEMO_LOGIN` | Build-time environment of `npm run build`, inlined into the bundle; `compose.prod.yaml` defaults it to `true` | Owner | `true` shows the landing page's demo student and staff sign-in buttons. Anything else hides them. The API decides whether demo sign-in actually works |
| `LINE_LIFF_URL` | `line_liff_url` in `infra/demo/terraform.tfvars`, passed to the task as plain environment | Owner | `https://liff.line.me/<LIFF id>`, which the button on a notification card opens. Public. Empty sends cards without a button |
| Budget email and limit | `notification_email` and `monthly_limit_usd` in the gitignored `infra/budget/terraform.tfvars` | Owner | Where the budget notifications go, and the monthly ceiling in USD |
| Alarm email (optional) | `alarm_notification_email` in `infra/demo/terraform.tfvars` | Owner | Where the three CloudWatch alarms send. Empty creates no SNS topic |

The placeholders are documented in `.env.example`, `web/.env.example`,
`infra/demo/terraform.tfvars.example` and `infra/budget/terraform.tfvars.example`.
None of them holds a real value. `terraform output required_ssm_parameters`
prints the two parameter names from the code, so this table cannot drift from
it.

Agents do not create, fill or read any of these, including the ones that are
not secret. A loop that never holds a value cannot leak one, and the
non-secret ones still contain the owner's email address and channel
identifiers.

## Prerequisites

- A recent AWS CLI v2, one that has `aws login`.
- Terraform 1.9 or later: `brew install terraform`.
- Docker, running.
- Node 22, and `jq` (`brew install jq`).
- In the LINE Developers console, under one provider:
  - A **LINE Login** channel. Its channel id is `line_channel_id`. While the
    channel is in Developing status, only its admins and testers can sign in,
    so add the student test account as a tester.
  - A **LIFF app** on that channel with the `openid` scope. Its LIFF id is
    `VITE_LIFF_ID`. Its endpoint URL becomes the `demo_url` in deploy step 10.
  - A **Messaging API** channel. Issue its long-lived channel access token. A
    student receives a push only after adding its official account as a friend.
- The budget, applied first (deploy step 2) and never destroyed.

## Deploy

Run everything from the repository root, in one shell, on a clean checkout of
the commit you mean to deploy. The code blocks carry no `#` comments, because
an interactive zsh passes them to the command as arguments.

The cluster, service, task family, target group, database and log group names
below assume the defaults `project_name = "au-van"` and `environment = "demo"`.
They are not Terraform outputs.

1. Sign in, and check that the printed ARN ends in `user/noel-admin`.

   ```sh
   export AWS_REGION=ap-southeast-1
   aws login --profile auvan
   ```

   The AWS provider is pinned to 5.x (`versions.tf`) and may not read an
   `aws login` session directly, and the credentials the session hands out last
   about fifteen minutes, less than an apply that creates the database. Do not
   export them into the shell. Add this profile to `~/.aws/config` once, so
   that Terraform and the CLI ask the session for fresh credentials whenever
   the old ones expire:

   ```ini
   [profile auvan-tf]
   credential_process = aws configure export-credentials --profile auvan --format process
   ```

   Then use it for every step that follows:

   ```sh
   export AWS_PROFILE=auvan-tf
   aws sts get-caller-identity --query Arn --output text
   ```

2. Apply the budget. Set `notification_email` and `monthly_limit_usd` first.

   ```sh
   cp infra/budget/terraform.tfvars.example infra/budget/terraform.tfvars
   terraform -chdir=infra/budget init
   terraform -chdir=infra/budget apply
   ```

   `init` installs the provider build pinned in the committed
   `.terraform.lock.hcl` ([infra/README.md](../infra/README.md#conventions)).

3. Create the two SecureString parameters. The JWT key is generated straight
   into the command, and the LINE token is typed into a silent prompt, so
   neither appears on screen or in shell history.

   ```sh
   aws ssm put-parameter --name /au-van/demo/jwt-secret --type SecureString \
     --value "$(openssl rand -base64 32)"

   read -rs LINE_TOKEN
   aws ssm put-parameter --name /au-van/demo/line-channel-access-token \
     --type SecureString --value "$LINE_TOKEN"
   unset LINE_TOKEN
   ```

   ADR-012 puts this before the topology. A task whose parameters are missing
   fails with a resource-initialization error naming them.

4. Write the demo tfvars.

   ```sh
   cp infra/demo/terraform.tfvars.example infra/demo/terraform.tfvars
   TAG=$(git rev-parse --short=12 HEAD)
   echo "$TAG"
   ```

   Edit `infra/demo/terraform.tfvars`:

   - `api_image_tag` = the printed `$TAG`. Never `latest`: the repository's
     tags are immutable.
   - `line_channel_id` = the Login channel id.
   - `line_liff_url` = `https://liff.line.me/<your LIFF id>`.
   - `db_multi_az = true`, for the evidence session.
   - `api_min_tasks = 2`, for the evidence session. `api_max_tasks` stays `2`.
   - `alarm_notification_email`, optionally. Confirm the subscription email
     AWS sends to it.

5. Apply the demo.

   ```sh
   terraform -chdir=infra/demo init
   terraform -chdir=infra/demo apply
   terraform -chdir=infra/demo output required_ssm_parameters
   ```

   **Neither half works yet, and that is expected.** The ECR repository is
   created by this apply, so no image exists at `$TAG`: ECS reports a pull
   failure and the target group stays unhealthy. The web bucket is empty, so the
   distribution has nothing to serve. Check that `required_ssm_parameters`
   matches the two names from step 3.

   If an apply stops with `ExpiredToken`, Terraform marks whatever it was still
   waiting on as tainted, even a database that finished creating, and the next
   apply would destroy and recreate it. Check the database is `available`, then
   clear the mark before applying again:

   ```sh
   aws rds describe-db-instances --db-instance-identifier au-van-demo-db \
     --query 'DBInstances[0].DBInstanceStatus' --output text
   terraform -chdir=infra/demo untaint aws_db_instance.main
   ```

   Some AWS rules are checked only by a real apply, not by `validate` or the
   mocked tests: a security-group rule description, for one, may not contain
   an apostrophe.

   ```sh
   REPO=$(terraform -chdir=infra/demo output -raw ecr_repository_url)
   WEB_BUCKET=$(terraform -chdir=infra/demo output -raw web_bucket)
   DEMO_URL=$(terraform -chdir=infra/demo output -raw demo_url)
   ```

6. Build and push the API image. The task definition's `runtime_platform` is
   `X86_64` (`infra/demo/compute.tf`), so build for `linux/amd64`. On Apple
   Silicon this runs under emulation and takes several minutes.

   ```sh
   aws ecr get-login-password | docker login --username AWS --password-stdin "${REPO%%/*}"
   docker build --platform linux/amd64 -t "$REPO:$TAG" api
   docker push "$REPO:$TAG"
   ```

7. Build and upload the web bundle. The empty `VITE_API_BASE_URL` and
   `VITE_E2E_AUTH` override any ignored `web/.env`, which would otherwise inline
   `http://localhost:8080` into the bundle. Both greps must print nothing.

   ```sh
   (cd web && npm ci && VITE_API_BASE_URL= VITE_E2E_AUTH= VITE_LIFF_ID=<your LIFF id> npm run build)
   grep -rl 'localhost:8080' web/dist
   grep -rl 'auvan-e2e-sign-in' web/dist
   aws s3 sync web/dist "s3://$WEB_BUCKET/" --delete
   ```

8. Restart the service now that the image exists, wait for it to settle, and
   check that the health endpoint answers `200` with `"status":"UP"` through
   CloudFront.

   ```sh
   aws ecs update-service --cluster au-van-demo-cluster --service au-van-demo-api \
     --force-new-deployment
   aws ecs wait services-stable --cluster au-van-demo-cluster --services au-van-demo-api
   curl -i "$DEMO_URL/actuator/health"
   ```

   Deployments roll: the replacement tasks start before the old ones stop, so
   there is no downtime, and the task count briefly doubles.

   If it does not settle, read
   `aws ecs describe-services --cluster au-van-demo-cluster --services au-van-demo-api --query 'services[0].events[:5]'`
   and `aws logs tail /ecs/au-van-demo/api --since 15m`.

9. Create the first administrator. Your LINE user id is under **Your user ID**
   on the Login channel's Basic settings tab.

   An ECS `run-task` override can replace a container's command and
   environment, but not its entrypoint. The API image's entrypoint is
   `java -jar /app/app.jar`, so a command override only passes arguments to the
   main application. Instead, register a one-off copy of the task definition
   whose entrypoint is Spring Boot's `PropertiesLauncher`. That launcher reads
   the main class from `LOADER_MAIN`, and the run-task override supplies it.
   The task should exit `0` and log `Administrator bootstrap completed.`

   ```sh
   BOOTSTRAP_TD=$(aws ecs register-task-definition --cli-input-json "$(
     aws ecs describe-task-definition --task-definition au-van-demo-api \
       --query taskDefinition --output json |
     jq '{family: "au-van-demo-admin-bootstrap", taskRoleArn, executionRoleArn, networkMode,
          requiresCompatibilities, cpu, memory, runtimePlatform,
          containerDefinitions: [.containerDefinitions[0] | .entryPoint =
            ["java", "-cp", "/app/app.jar", "org.springframework.boot.loader.launch.PropertiesLauncher"]]}'
   )" --query taskDefinition.taskDefinitionArn --output text)

   TASK=$(aws ecs run-task --cluster au-van-demo-cluster --launch-type FARGATE \
     --task-definition "$BOOTSTRAP_TD" \
     --network-configuration "$(aws ecs describe-services --cluster au-van-demo-cluster \
       --services au-van-demo-api --query 'services[0].networkConfiguration' --output json)" \
     --overrides '{"containerOverrides":[{"name":"api","environment":[
       {"name":"LOADER_MAIN","value":"com.auvan.api.auth.bootstrap.AdminBootstrapApplication"},
       {"name":"ADMIN_BOOTSTRAP_LINE_SUBJECT","value":"<your LINE user id>"}]}]}' \
     --query 'tasks[0].taskArn' --output text)
   aws ecs wait tasks-stopped --cluster au-van-demo-cluster --tasks "$TASK"
   aws ecs describe-tasks --cluster au-van-demo-cluster --tasks "$TASK" \
     --query 'tasks[0].containers[0].exitCode'
   aws logs tail /ecs/au-van-demo/api --since 10m | grep 'Administrator bootstrap completed'
   aws ecs deregister-task-definition --task-definition "$BOOTSTRAP_TD" --query taskDefinition.status
   ```

   It is safe to repeat, and promotes the user if one already exists. If you
   signed in before this step, reload the app so that a new token carries the
   administrator role.

10. In the LINE Developers console, set the LIFF app's endpoint URL to
    `$DEMO_URL`. Each new distribution gets a new `*.cloudfront.net` domain, so
    repeat this after every teardown and redeploy.

To deploy a later commit, build and push the new tag first, set
`api_image_tag` to it, and apply. For the web, repeat step 7.

## Smoke test

- [ ] `curl -i "$DEMO_URL/actuator/health"` answers `200` with `"status":"UP"`.
- [ ] On a phone, open `https://liff.line.me/<your LIFF id>` from LINE and sign
      in.
- [ ] As the administrator, create a seat layout, a route, a van and a
      departure under `/admin/seat-layouts`, `/admin/routes`, `/admin/vans`
      and `/admin/trips`.
- [ ] As a student (a second LINE account), pick that route and book a seat on
      that departure.
- [ ] Upload a payment slip for the booking.
- [ ] As the administrator, approve it under `/admin/payments`.
- [ ] The student's phone receives "Your payment is approved and your booking is
      confirmed." from the official account. If it does not, check that both
      channels share a provider and that the student added the account as a
      friend.
- [ ] Open `$DEMO_URL/admin/payments` directly and reload it. The Payment review
      page loads, not an S3 `AccessDenied` document.
      `curl -s -o /dev/null -w '%{http_code} %{content_type}\n' "$DEMO_URL/admin/payments"`
      prints `200 text/html`.
- [ ] Sign in as the student in a desktop browser and copy the bearer token
      from any `/api/v1` request in the developer tools. An admin path answers
      `403` with that token and `401` with none:

      ```sh
      read -rs STUDENT_TOKEN
      curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $STUDENT_TOKEN" \
        "$DEMO_URL/api/v1/admin/access-check"
      curl -s -o /dev/null -w '%{http_code}\n' "$DEMO_URL/api/v1/admin/access-check"
      unset STUDENT_TOKEN
      ```

## Evidence for the portfolio

Before you share any of it, crop or blur the account id. It appears in the
console's account menu, in every ARN, and in `ecr_repository_url`, which the
apply summary prints. Use test LINE accounts in the recording.

- [ ] The `terraform apply` summary: `Apply complete! Resources: …` and the
      outputs.
- [ ] The ECS service with 2 running tasks in 2 AZs: the service's Tasks tab,
      and the zones from
      `aws ecs describe-tasks --cluster au-van-demo-cluster --tasks $(aws ecs list-tasks --cluster au-van-demo-cluster --service-name au-van-demo-api --query taskArns --output text) --query 'tasks[].[availabilityZone,lastStatus]' --output table`.
- [ ] The target group `au-van-demo-api` with every target `healthy`.
- [ ] The database `au-van-demo-db` with Multi-AZ: Yes.
- [ ] The distribution's Behaviors tab, showing the four behaviours.
- [ ] The three `au-van-demo-*` CloudWatch alarms and the log group
      `/ecs/au-van-demo/api` showing the Spring startup.
- [ ] The `au-van-monthly-cost` budget.
- [ ] A 2–3 minute phone recording of the smoke test's student and
      administrator journey.
- [ ] The `terraform destroy` output: `Destroy complete! Resources: …`.

## Teardown

1. Destroy the demo. CloudFront must be disabled before it can be deleted, so
   this takes a while.

   ```sh
   terraform -chdir=infra/demo destroy
   ```

   `force_delete` on the ECR repository removes its images, and `force_destroy`
   on both buckets removes their objects, so neither needs emptying first.

2. Delete the two parameters. They cost nothing, but an unused secret should
   not exist. Step 3 recreates them next time.

   ```sh
   aws ssm delete-parameters --names /au-van/demo/jwt-secret /au-van/demo/line-channel-access-token
   ```

3. Confirm that nothing billable remains. Each command should print nothing, or
   an empty list:

   ```sh
   aws rds describe-db-instances --query 'DBInstances[].DBInstanceIdentifier'
   aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName'
   aws ecs list-clusters --query clusterArns
   aws ec2 describe-network-interfaces --query 'NetworkInterfaces[?Association.PublicIp].NetworkInterfaceId'
   aws ec2 describe-addresses --query 'Addresses[].PublicIp'
   aws cloudfront list-distributions --query 'DistributionList.Items[].[Id,Comment]'
   aws ecr describe-repositories --query 'repositories[].repositoryName'
   ```

   The RDS-managed database secret can remain in Secrets Manager, scheduled for
   deletion, during its recovery window. That is expected:
   `aws secretsmanager list-secrets --include-planned-deletion --query 'SecretList[].[Name,DeletedDate]'`.

4. Confirm that the budget survived. Do not destroy `infra/budget`. The first
   command lists `au-van-monthly-cost` and its limit, and the plan reports
   `No changes.` The console shows the same budget under Billing and Cost
   Management, then Budgets.

   ```sh
   aws budgets describe-budgets \
     --account-id "$(aws sts get-caller-identity --query Account --output text)" \
     --query 'Budgets[].[BudgetName,BudgetLimit.Amount]'
   terraform -chdir=infra/budget plan
   ```

## Cost

This is an estimate. Check it in the
[AWS Pricing Calculator](https://calculator.aws/) for `ap-southeast-1` before you
rely on it. With two tasks and a Multi-AZ database, the demo costs roughly
**$0.15–0.25 an hour**:

| Line | Rough hourly cost |
|---|---|
| Two Fargate tasks, 0.5 vCPU and 1 GB each | $0.06 |
| `db.t4g.micro` Multi-AZ, with 20 GB gp3 on each side | $0.06 |
| Application load balancer | $0.03 |
| Public IPv4 addresses (two tasks, two load-balancer nodes) | $0.02 |
| CloudFront, S3, CloudWatch, Secrets Manager, ECR | Cents for a session |

The module defaults, one task and a single-AZ database, cost roughly $0.10 an
hour. Each deployment also runs double the tasks for a few minutes. Every line
bills while the demo is up, whether anyone is using it or not, so deploy,
capture the evidence, and destroy in one sitting.

## Always-on host

The live demo runs on one AWS EC2 instance
([ADR-015](adr/015-live-demo-on-an-ec2-host.md), which keeps the deploy design of
[ADR-014](adr/014-free-always-on-host-with-ssh-deploys.md)), separate from the AWS
topology above and from Terraform. `compose.prod.yaml` overlays `compose.yaml`
there: Caddy serves `https://$PUBLIC_HOST` and is the only container that
publishes ports, and Redis is not started. Every step here belongs to the
owner, and no value from the server's `.env` ever goes into a chat, a commit or
a workflow log.

### The host

The owner created it with the AWS CLI on 2026-10-04, in `ap-southeast-1`:

- A `t4g.small` instance (2 vCPU, 2 GB, arm64) from the Ubuntu 24.04 arm64
  image, with the owner's SSH key and IMDSv2 required.
- A 20 GB encrypted gp3 root volume.
- An Elastic IP, so the address survives a stop and start and the DNS record
  below never needs updating.
- A security group that accepts TCP 22, 80 and 443 and nothing else.

It costs about $17 a month, paid from AWS credits.

`PUBLIC_HOST` is `auvan.duckdns.org`, a free DuckDNS subdomain whose A record
points at the Elastic IP. The owner manages it at duckdns.org, signed in with
GitHub. A name needs no DNS at all if it is the address with dashes for dots,
followed by `.sslip.io`: `203.0.113.7` becomes `203-0-113-7.sslip.io`.

### Bootstrap

```sh
ssh ubuntu@<public address>
curl -fsSLO https://raw.githubusercontent.com/NoelPOS/au-van-platform/main/deploy/bootstrap.sh
sudo bash bootstrap.sh
```

It is safe to re-run. It installs Docker Engine and the compose plugin from
Docker's apt repository, accepts TCP 80 and 443 ahead of any iptables `REJECT`
rule (live and in `/etc/iptables/rules.v4`, which `netfilter-persistent`
restores at boot), adds a 4 GB swapfile, turns on unattended upgrades, creates
a `deploy` user in the `docker` group, clones the repository to `/opt/au-van`,
and installs the nightly backup in `/etc/cron.d/au-van-backup`. The iptables
step is for images that ship a `REJECT` rule, as Oracle Cloud's Ubuntu does;
on EC2 the security group is the firewall and the step is harmless.

### Pull with a deploy key

The repository is public, so the `https://` clone above works, but the live
server pulls over SSH with a read-only deploy key instead, which keeps working
if the repository goes private again. As `deploy`, create a key used for
nothing else, pin GitHub's host key, and point `github.com` at the new key:

```sh
sudo -iu deploy
ssh-keygen -t ed25519 -N "" -C au-van-live-readonly -f ~/.ssh/github_ro
ssh-keyscan -t ed25519 github.com > ~/.ssh/known_hosts
ssh-keygen -lf ~/.ssh/known_hosts
printf 'Host github.com\n  IdentityFile ~/.ssh/github_ro\n  IdentitiesOnly yes\n' > ~/.ssh/config
```

Compare the printed fingerprint with GitHub's published SSH key fingerprints
before going on. Then, from a machine signed in to `gh`, add the public half,
`~/.ssh/github_ro.pub`, as a deploy key. `gh` makes it read-only unless told
otherwise:

```sh
gh repo deploy-key add github_ro.pub --repo NoelPOS/au-van-platform \
  --title "au-van-live (EC2, read-only)"
```

Still as `deploy`, clone over SSH, and then run `bootstrap.sh` again. It skips
its own `https://` clone because `/opt/au-van/.git` already exists:

```sh
git clone --single-branch --branch main git@github.com:NoelPOS/au-van-platform.git /opt/au-van
```

### Fill the server's `.env`

```sh
sudo -u deploy sh -c 'umask 077 && cp /opt/au-van/.env.example /opt/au-van/.env'
sudo -u deploy nano /opt/au-van/.env
```

Generate every secret on the server, not on a laptop:

- `PUBLIC_HOST`: the host name above.
- `POSTGRES_PASSWORD`: `openssl rand -base64 24`.
- `JWT_SECRET`: `openssl rand -base64 32`.
- `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`: `openssl rand -hex 16`
  each. They are the object store's root credential, not an AWS key.
- `LINE_CHANNEL_ID`, `LINE_CHANNEL_ACCESS_TOKEN`, `LINE_LIFF_URL` and
  `VITE_LIFF_ID`, as in the secrets contract above.
- `DEMO_STAFF_PASSCODE`: `openssl rand -base64 24`. It signs in the demo
  administrator through `POST /api/v1/auth/demo/staff`
  ([ADR-020](adr/020-demo-sign-in.md)), and its length is the only protection
  against guessing, so never shorten it. Leave it empty and staff demo sign-in
  answers `404`.
- `DEMO_STAFF_TOKEN_TTL`: how long a demo staff sign-in lasts, as an ISO-8601
  duration. Leave it as `PT2H` or remove the line; an empty value breaks staff
  demo sign-in.
- `DEMO_LOGIN_ENABLED`: leave it empty. `compose.prod.yaml` turns demo sign-in
  on for this host when it is empty; set it to `false` to turn both demo
  endpoints off.
- `ROLLING_SCHEDULE_ENABLED`: leave it empty. `compose.prod.yaml` turns it on,
  so every night at 00:05 Bangkok time the API fills the next 7 days from the
  day template named by `ROLLING_SCHEDULE_TEMPLATE` (default `Weekday`). It
  also runs once at startup. Departures that already exist or were cancelled
  are left alone. Set it to `false` to schedule every trip by hand.

Leave `CORS_ALLOWED_ORIGINS` and `PAYMENT_PROOF_ENDPOINT` as they are:
`compose.prod.yaml` sets the first to `https://$PUBLIC_HOST` and `compose.yaml`
sets the second.

### Continuous deployment

`.github/workflows/deploy.yml` runs after **Continuous integration** succeeds on
a push to `main`, and from the Actions tab by hand. It SSHes to the server as
`deploy`, runs `deploy/deploy.sh` on the commit CI checked, and then requires
`https://$PUBLIC_HOST/actuator/health` to answer `"status":"UP"`. Until
`DEPLOY_HOST` is set, a run after CI skips the deploy with a notice, and a run by
hand fails.

The repository is public. Secret scanning and push protection are on, and a
workflow run from an outside contributor's pull request waits for approval.
Only `main` can use the `production` environment, so no pull request reaches
the deploy key.

1. On your laptop, create a key used for nothing else:
   `ssh-keygen -t ed25519 -N '' -C au-van-deploy -f au-van-deploy`.
2. On the server, append the public key to
   `/home/deploy/.ssh/authorized_keys`, on one line, bound to the deploy script:

   ```text
   command="/opt/au-van/deploy/deploy.sh",restrict ssh-ed25519 AAAA... au-van-deploy
   ```

   `restrict` turns off forwarding and terminals. The client's command, the
   commit sha, reaches `deploy.sh` as `SSH_ORIGINAL_COMMAND`, which it refuses
   unless it is a full 40-character sha.
3. On the server, print the host key line to pin:
   `awk -v h="$PUBLIC_HOST" '{print h, $1, $2}' /etc/ssh/ssh_host_ed25519_key.pub`.
   Reading it on the server, rather than with `ssh-keyscan` from elsewhere, is
   what makes the pin trustworthy.
4. In the repository settings, create an environment named `production` whose
   deployment branches are limited to `main`, and give it three secrets:
   `DEPLOY_HOST` (the host name), `DEPLOY_SSH_KEY` (the contents of the
   private key file `au-van-deploy`) and `DEPLOY_KNOWN_HOSTS` (the line from
   step 3). Then delete the private key from your laptop.

All of this is in place for the live host: the three secrets are set in
`production`, and the first deploy after CI
([run 37192159826](https://github.com/NoelPOS/au-van-platform/actions/runs/37192159826))
succeeded on 2026-10-04.

### First deploy

```sh
sudo -u deploy /opt/au-van/deploy/deploy.sh
curl -fsS "https://$PUBLIC_HOST/actuator/health"
```

`deploy.sh` refuses to run without `/opt/au-van/.env`. It fetches `main`,
checks out its tip (or the sha it is given), rebuilds and restarts the stack,
waits until every container reports healthy, and prunes dangling images. Caddy
obtains the certificate when it first starts, so the first `curl` may fail for a
few seconds.

Then:

1. Create the first administrator with your LINE user id, as in deploy step 9
   above. The process should exit `0` and log
   `Administrator bootstrap completed.`

   ```sh
   cd /opt/au-van
   sudo -u deploy docker compose -f compose.yaml -f compose.prod.yaml run --rm --no-deps \
     -e LOADER_MAIN=com.auvan.api.auth.bootstrap.AdminBootstrapApplication \
     -e ADMIN_BOOTSTRAP_LINE_SUBJECT='<your LINE user id>' \
     --entrypoint 'java -cp /app/app.jar org.springframework.boot.loader.launch.PropertiesLauncher' api
   ```

2. In the LINE Developers console, set the LIFF app's endpoint URL to
   `https://$PUBLIC_HOST`. It changes only if `PUBLIC_HOST` does.
3. Set the Messaging API channel's webhook URL to
   `https://$PUBLIC_HOST/api/line/webhook`. The API answers `200` and ignores
   what LINE sends, so it does not check the signature yet; "Contact staff"
   messages land in the Official Account's chat inbox.
4. Nothing to do for the rich menu: the API installs it on startup with
   `LINE_CHANNEL_ACCESS_TOKEN` and `LINE_LIFF_URL`, links "About AU-Van" to
   `https://$PUBLIC_HOST`, and deletes the old menu once the new one is the
   default. `scripts/line/README.md` says how to change it.
5. Run the smoke test above against `https://$PUBLIC_HOST`.

### Change the host name

1. Point the new name at the Elastic IP: at duckdns.org for a DuckDNS name, or
   nothing to do for an sslip.io one.
2. Set `PUBLIC_HOST` to it in `/opt/au-van/.env`, and redeploy with
   `sudo -u deploy /opt/au-van/deploy/deploy.sh`. Caddy obtains a certificate
   for the new name, and `CORS_ALLOWED_ORIGINS` follows it.
3. Update `DEPLOY_HOST`, and replace `DEPLOY_KNOWN_HOSTS` with the line from
   continuous deployment step 3, printed again now that `PUBLIC_HOST` has
   changed. The pin names the host, so the old line no longer matches.
4. Set the LIFF app's endpoint URL to the new `https://$PUBLIC_HOST`.
5. Set the webhook URL to the new `https://$PUBLIC_HOST/api/line/webhook`, and
   bump `MENU_NAME` in `RichMenuSync.java` so the next deploy reinstalls the
   rich menu with the new "About AU-Van" link.

### Rollback

Deploy an earlier commit of `main` by its full sha:

```sh
cd /opt/au-van
sudo -u deploy git log --oneline -10 origin/main
sudo -u deploy deploy/deploy.sh "$(sudo -u deploy git rev-parse <short sha>)"
```

The next push to `main` deploys its tip again. A rollback does not undo a
database migration; restore a backup for that.

### Sharing a host

Since 2026-12-09 the live stack runs on VetMiMi's instance in `ap-southeast-2`
([ADR-023](adr/023-share-the-live-host-with-another-site.md)), and the
dedicated `ap-southeast-1` instance above is gone. VetMiMi's Caddy owns ports
80 and 443 and the certificate for `auvan.duckdns.org`, and forwards to this
stack's Caddy on the `shared-edge` Docker network.

- `/opt/au-van/.env` sets `SHARED_HOST=true`, so `deploy/deploy.sh` layers
  `compose.shared-host.yaml`: no published ports, `deploy/Caddyfile.shared-host`
  (plain HTTP, trusting the forwarded headers) and lower memory limits. The
  backup and restore commands below work unchanged.
- VetMiMi's Caddy imports `/srv/vetmimi/deploy/compose/caddy/sites/*.caddy`.
  `auvan.caddy` there holds:

  ```text
  auvan.duckdns.org {
  	reverse_proxy auvan-proxy:80
  }
  ```

  After editing it, reload VetMiMi's Caddy from `/srv/vetmimi/deploy/compose`
  with `docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`.
- The repository is cloned over `https://` as `deploy`, and the forced-command
  deploy key sits beside VetMiMi's in `/home/deploy/.ssh/authorized_keys`.
- Start VetMiMi before this stack: its compose project creates `shared-edge`.

### Backups

At 03:00 server time, `deploy/backup.sh` writes a `pg_dump` in custom format to
`/opt/au-van/backups/` and keeps the newest seven. It logs to syslog as
`au-van-backup`. The dumps share the instance's disk and only `deploy` can read
them, so copy one off the server before any change you might want to undo:

```sh
ssh ubuntu@<public address> sudo cat /opt/au-van/backups/<file>.dump > <file>.dump
```

To restore one, as `deploy` in `/opt/au-van`, with the API stopped so nothing
writes during the restore:

```sh
docker compose -f compose.yaml -f compose.prod.yaml stop api
docker compose -f compose.yaml -f compose.prod.yaml exec -T postgres \
  sh -c 'pg_restore --clean --if-exists -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < backups/<file>.dump
docker compose -f compose.yaml -f compose.prod.yaml start api
```
