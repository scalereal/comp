# Self-hosted Comp AI: AWS integration from the CLI

This walkthrough sets up **Commercial AWS** in one sandbox account. Run it after the local Comp AI app is working. All AWS resources in the walkthrough are created and removed with the AWS CLI; the Comp AI connection is configured in the app itself.

```text
Local Comp AI API → AWS CLI profile → roleAssumer → CompAI-Auditor
                                                 ↳ CompAI-Remediator (optional)
```

Read-only scans and scheduled compliance checks need **no remediation role**. This walkthrough uses a dedicated IAM user and access key so it works without setting up IAM Identity Center. That key is long-lived: use it only for local sandbox testing, keep it out of the repo and logs, and delete it when done. For unattended deployments use a renewable runtime identity (for example an ECS task role) instead. Do not create root access keys.

## 1. Install AWS CLI v2 locally with mise

These commands assume Bash; run `bash` first if you use another shell. With mise installed:

```bash
mise use --global awscli@latest
aws --version
```

If `aws` is not on your PATH, use `mise exec awscli@latest -- aws --version` to verify the install and run `eval "$(mise activate bash)"` in your Bash session. To make activation persistent, put that `eval` line in your `~/.bashrc`. The version output should start with `aws-cli/2.`.

## 2. Choose your administrative shell

Use a separate **admin shell** for the IAM create/delete steps. You need an existing AWS administrator session; installing the CLI does not grant permissions.

- **If you have an admin profile locally**, open a separate terminal. If it uses SSO, run `aws sso login --profile sandbox-admin` first (substitute your real profile name). Define:
  ```bash
  admin_aws() { aws --profile sandbox-admin --no-cli-pager "$@"; }
  ```
- **If this is a fresh account with no local admin profile**, sign in to the AWS console as an authorized account administrator and open [AWS CloudShell](https://console.aws.amazon.com/cloudshell). CloudShell supplies the CLI and session credentials. Execute the admin commands there; you do not need to create IAM resources through console forms. Define:
  ```bash
  admin_aws() { aws --no-cli-pager "$@"; }
  ```

In the admin shell, set your expected account ID and confirm it matches before making changes:

```bash
ACCOUNT_ID='REPLACE_WITH_YOUR_12_DIGIT_ACCOUNT_ID'
admin_aws sts get-caller-identity --query '{Account:Account,Arn:Arn}' --output json
```

**Stop if the account differs.** The commands below assume `compai-local-runtime`, `roleAssumer`, and `CompAI-Auditor` do not already exist. If you find existing resources with these names, do not overwrite or delete them to follow this guide. Use a fresh sandbox or choose distinct names and substitute them consistently. Run each block in order; if a command fails, fix it before proceeding.

## 3. Create the local runtime user and assumer role

In the **admin shell**, create a programmatic-only IAM user. Do not create a console password or add it to groups.

```bash
RUNTIME_USER='compai-local-runtime'
ASSUMER_ROLE='roleAssumer'
AUDITOR_ROLE='CompAI-Auditor'
REMEDIATOR_ROLE='CompAI-Remediator'
AUDITOR_ARN="arn:aws:iam::${ACCOUNT_ID}:role/${AUDITOR_ROLE}"

RUNTIME_ARN=$(admin_aws iam create-user --user-name "$RUNTIME_USER" \
  --query User.Arn --output text)
printf '%s\n' "$RUNTIME_ARN"
```

Create the assumer role. Its trust policy names the IAM user, not the auditor role. There is **no External ID** on this first hop.

```bash
ASSUMER_ARN=$(admin_aws iam create-role --role-name "$ASSUMER_ROLE" \
  --assume-role-policy-document "$(cat <<EOF
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"AWS":"$RUNTIME_ARN"},"Action":"sts:AssumeRole"}]}
EOF
)" --query Role.Arn --output text)
printf '%s\n' "$ASSUMER_ARN"
```

If AWS reports `Invalid principal` for the newly created user, verify it exists with `admin_aws iam get-user --user-name "$RUNTIME_USER"`, wait briefly for IAM propagation, and retry the failed role creation. Do not loosen the trust policy.

Give the user permission to assume **only** `roleAssumer`, and give `roleAssumer` permission to assume **only** the auditor (created next):

```bash
admin_aws iam put-user-policy --user-name "$RUNTIME_USER" --policy-name CompAILocalAssume \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"sts:AssumeRole\",\"Resource\":\"$ASSUMER_ARN\"}]}"
admin_aws iam put-role-policy --role-name "$ASSUMER_ROLE" --policy-name CompAIAssumeAuditor \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"sts:AssumeRole\",\"Resource\":\"$AUDITOR_ARN\"}]}"
```

## 4. Create the read-only auditor role

In Comp AI, open your workspace and go to **Cloud Tests → AWS → Connect → Commercial AWS**. Copy the External ID from the setup script shown in the dialog (the app uses your Comp AI organization ID). Leave the dialog open. **Don't run the unmodified script:** it trusts the hosted Comp AI principal. The CLI commands below use your own assumer instead.

In the **admin shell**, replace `PASTE_EXTERNAL_ID_HERE` in the first line with just the value from Comp AI, such as `org_…`. The `jq` command safely quotes that value in JSON. Install `jq` with `mise use --global jq@latest` if it isn't available in the admin shell.

```bash
EXTERNAL_ID='PASTE_EXTERNAL_ID_HERE'
TARGET_TRUST=$(jq -cn --arg principal "$ASSUMER_ARN" --arg external "$EXTERNAL_ID" '
  {Version:"2012-10-17", Statement:[{Effect:"Allow", Principal:{AWS:$principal},
    Action:"sts:AssumeRole", Condition:{StringEquals:{"sts:ExternalId":$external}}}]}')
printf '%s\n' "$TARGET_TRUST" | jq .
```

Check that `Principal.AWS` is your assumer ARN and `sts:ExternalId` is only the value shown in Comp AI, not shell commands or a placeholder. Then create the role:

```bash
admin_aws iam create-role --role-name "$AUDITOR_ROLE" \
  --assume-role-policy-document "$TARGET_TRUST" --query Role.Arn --output text
```

If `create-role` reports `EntityAlreadyExists`, first verify the role belongs to this sandbox setup with `admin_aws iam get-role --role-name "$AUDITOR_ROLE"`. Only if it's yours, replace its trust with `admin_aws iam update-assume-role-policy --role-name "$AUDITOR_ROLE" --policy-document "$TARGET_TRUST"`. Don't modify an unrelated role.

Attach the audit permissions:

```bash
admin_aws iam attach-role-policy --role-name "$AUDITOR_ROLE" \
  --policy-arn arn:aws:iam::aws:policy/SecurityAudit
admin_aws iam attach-role-policy --role-name "$AUDITOR_ROLE" \
  --policy-arn arn:aws:iam::aws:policy/job-function/ViewOnlyAccess
admin_aws iam put-role-policy --role-name "$AUDITOR_ROLE" --policy-name CompAI-CostExplorer \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"ce:GetCostAndUsage","Resource":"*"}]}'
admin_aws iam put-role-policy --role-name "$AUDITOR_ROLE" --policy-name CompAI-ExtraReadAccess \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["ssm:GetDocument","ssm:DescribeDocument","ssm:ListDocuments","iam:GetLoginProfile"],"Resource":"*"}]}'
```

## 5. Configure the local runtime profile and test the first hop

In the **admin shell**, create one key. AWS only shows the secret at creation. Don't redirect this output into the repo, paste it into chat, or share the terminal output.

```bash
admin_aws iam create-access-key --user-name "$RUNTIME_USER" --query AccessKey --output json
```

Copy the `AccessKeyId` and `SecretAccessKey` into the **local** AWS CLI prompts below. In a new local terminal, set up dedicated files so cleanup cannot erase your normal AWS profiles:

```bash
COMP_AWS_DIR="$HOME/.aws/compai-sandbox"
# If the next mkdir for COMP_AWS_DIR reports that it exists, stop and choose a new path.
mkdir -m 700 -p "$HOME/.aws"
mkdir -m 700 "$COMP_AWS_DIR"
export AWS_SHARED_CREDENTIALS_FILE="$COMP_AWS_DIR/credentials"
export AWS_CONFIG_FILE="$COMP_AWS_DIR/config"
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE AWS_DEFAULT_PROFILE
(umask 077; aws configure --profile comp-sandbox)
```

Enter the new **access key ID**, **secret access key**, `us-east-1` for the default region, and `json` for the output format. Use those same config and credentials file variables in the shell that starts Comp AI. Then test:

```bash
ACCOUNT_ID='REPLACE_WITH_YOUR_12_DIGIT_ACCOUNT_ID'
export AWS_PROFILE=comp-sandbox
export SECURITY_HUB_ROLE_ASSUMER_ARN="arn:aws:iam::${ACCOUNT_ID}:role/roleAssumer"
aws sts get-caller-identity --query Arn --output text
aws sts assume-role --role-arn "$SECURITY_HUB_ROLE_ASSUMER_ARN" \
  --role-session-name CompAILocalTest --query 'AssumedRoleUser.Arn' --output text
```

The first result should end in `user/compai-local-runtime`; the second should end in `assumed-role/roleAssumer/CompAILocalTest`. The second command queries only the role ARN, so it won't print the temporary credentials.

## 6. Connect Comp AI and verify automation

The API needs `ENCRYPTION_KEY` to save integration credentials. If this is a fresh local database and the key is missing, generate one with `openssl rand -hex 32` and add it to the ignored `apps/api/.env` file as `ENCRYPTION_KEY=<generated value>`. If your database already contains encrypted integration credentials, use the original key instead. Keep it private and stable across restarts; changing it makes existing credentials unreadable.

1. Stop any existing API dev process. In the **same local shell** you just configured, from the repo root run `cd apps/api && bun run dev`. This starts Nest and the Trigger.dev dev worker. Do not put the actual AWS access key in Comp AI's `.env` or in the connection form.
2. In the Comp AI dialog, enter the **auditor ARN** (`arn:aws:iam::463470946091:role/CompAI-Auditor`), a connection name, and the regions to scan. Leave remediation blank. Click **Connect**.
3. Go to **Cloud Tests → AWS**, select your connection, then open **Scan Results** and click **Scan** in the header. This runs the connection's enabled checks together; the **Services** tab configures what is scanned. The scan endpoint requires the Comp AI workspace permission `integration:update`. Check that the run completes. A successful connection test only proves STS works; the scan also tests the worker-to-API path. An empty account may have few findings.
4. For background jobs, configure the worker's `BASE_URL` to an API URL reachable **from the worker** (local default: `http://localhost:3333`). Set the same `SERVICE_TOKEN_TRIGGER` on the API and worker, and configure the Trigger.dev project/dev credentials (`TRIGGER_PROJECT_ID`, `TRIGGER_SECRET_KEY`) for your environment. The API assumes the AWS roles; the worker doesn't need the long-lived AWS key. For scheduled runs, verify `cloud-security-schedule` is registered and active in the intended Trigger.dev environment (repo cron: **05:00 UTC daily**).

| Symptom | Check |
|---|---|
| `Could not load credentials from any providers` | Start Nest from the shell with all three `AWS_*` profile/file variables set; verify `aws sts get-caller-identity` there. |
| CLI `AssumeRole` test says `AccessDenied` | Check the user policy and `roleAssumer` trust in step 3. |
| CLI first hop works, but Comp AI connection fails | Check `SECURITY_HUB_ROLE_ASSUMER_ARN`, the auditor ARN, and the auditor trust's exact principal and External ID. The API logs distinguish the two hops. |
| Connection works, but scan stays queued or fails | Check the Trigger.dev worker, `BASE_URL`, `SERVICE_TOKEN_TRIGGER`, and scan task logs before changing IAM. |

### Optional: allow a specific AWS auto-fix

Skip this for read-only automation. If the **EBS encryption by default** finding offers a **Fix** in your deployment, you can try it with a separate write role. The example grants only the read and enable actions for that fix in `us-east-1`; it does **not** grant rollback or other fixes. Enabling it changes the default for new EBS volumes, not existing volumes. Avoid the broad starter remediation script unless you have reviewed every permission it grants.

In the **admin shell** (using the same variables as above):

```bash
REMEDIATOR_ARN=$(admin_aws iam create-role --role-name "$REMEDIATOR_ROLE" \
  --assume-role-policy-document "$TARGET_TRUST" --query Role.Arn --output text)
admin_aws iam put-role-policy --role-name "$REMEDIATOR_ROLE" --policy-name CompAIEbsDefaultEncryption \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["ec2:GetEbsEncryptionByDefault","ec2:EnableEbsEncryptionByDefault"],"Resource":"*","Condition":{"StringEquals":{"aws:RequestedRegion":"us-east-1"}}}]}'
admin_aws iam put-role-policy --role-name "$ASSUMER_ROLE" --policy-name CompAIAssumeRemediator \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",\"Action\":\"sts:AssumeRole\",\"Resource\":\"$REMEDIATOR_ARN\"}]}"
printf '%s\n' "$REMEDIATOR_ARN"
```

Save the printed ARN as the **Remediation Role ARN** on the connection. Rescan, then review the proposed change before applying the corresponding fix. For another fix, scope the role to the actions and resources that particular fix needs.

## 7. Cleanup

Remove/disconnect the sandbox AWS connection in Comp AI and stop the local API/worker. If you deployed a Trigger.dev environment solely for this test, disable its test schedule; don't disable a shared schedule. Cleanup removes credentials and IAM resources, **not AWS settings changed by a fix**. If you enabled EBS encryption by default as a test, retain the security setting unless you explicitly intend to restore the prior state.

Use the **admin shell** (recreate the `admin_aws` function if necessary), confirm the account with `admin_aws sts get-caller-identity`, and run the following **only for resources you created in this guide**. Run the optional block only if you created the remediator.

```bash
# First revoke the dedicated local runtime user's key(s), then delete the user.
KEY_IDS=$(admin_aws iam list-access-keys --user-name compai-local-runtime \
  --query 'AccessKeyMetadata[].AccessKeyId' --output text)
for key_id in $KEY_IDS; do
  admin_aws iam delete-access-key --user-name compai-local-runtime --access-key-id "$key_id"
done
admin_aws iam delete-user-policy --user-name compai-local-runtime --policy-name CompAILocalAssume
admin_aws iam delete-user --user-name compai-local-runtime
```

```bash
# Optional: only if you created the remediator.
admin_aws iam delete-role-policy --role-name roleAssumer --policy-name CompAIAssumeRemediator
admin_aws iam delete-role-policy --role-name CompAI-Remediator --policy-name CompAIEbsDefaultEncryption
admin_aws iam delete-role --role-name CompAI-Remediator
```

```bash
admin_aws iam detach-role-policy --role-name CompAI-Auditor \
  --policy-arn arn:aws:iam::aws:policy/SecurityAudit
admin_aws iam detach-role-policy --role-name CompAI-Auditor \
  --policy-arn arn:aws:iam::aws:policy/job-function/ViewOnlyAccess
admin_aws iam delete-role-policy --role-name CompAI-Auditor --policy-name CompAI-CostExplorer
admin_aws iam delete-role-policy --role-name CompAI-Auditor --policy-name CompAI-ExtraReadAccess
admin_aws iam delete-role --role-name CompAI-Auditor
admin_aws iam delete-role-policy --role-name roleAssumer --policy-name CompAIAssumeAuditor
admin_aws iam delete-role --role-name roleAssumer
```

Deleting the access key blocks new first-hop sessions; previously issued STS credentials may remain valid until expiry. If you get `DeleteConflict`, inspect the affected resource for additional policies or attachments and remove only those you own. This walkthrough didn't create any Identity Center users, permission sets, or organizations; don't remove any existing ones.

Finally, in the **local** terminal, remove only the dedicated files you created:

```bash
rm -f -- "$HOME/.aws/compai-sandbox/credentials" "$HOME/.aws/compai-sandbox/config"
rmdir -- "$HOME/.aws/compai-sandbox"
unset AWS_PROFILE AWS_CONFIG_FILE AWS_SHARED_CREDENTIALS_FILE SECURITY_HUB_ROLE_ASSUMER_ARN
```

If you chose a different dedicated directory, substitute that path. Leave your normal `~/.aws/config` and `~/.aws/credentials` untouched.
