# Day 1 — Complete Learning Notes: AWS IAM, MFA and AWS CLI

**Program:** Senior PostgreSQL and Cloud Database Engineering / AWS Solutions Architect Associate  
**Date:** December 26, 2026  
**Status:** IAM fundamentals and CLI policy simulation completed; AWS Budgets is next.

## 1. Why IAM exists

Imagine a financial services company using Amazon RDS. The DBA needs to manage databases and backups, a developer needs to view database configurations, and the finance team needs to view billing information. Giving everyone full account access would create security and operational risks.

AWS Identity and Access Management (IAM) answers two questions:

1. Who is making the request? (Authentication.)
2. What is that identity authorized to do? (Authorization.)

IAM is a global AWS service, not a service placed in a special global region. It controls access to AWS resources across regions within the applicable account and AWS partition. Ordinary daily AWS work should use an authorized non-root identity with the minimum necessary permissions.

## 2. IAM users, groups and policies

| Concept | Simple explanation | Database engineering example |
|---|---|---|
| IAM user | An AWS identity | A named lab administrator |
| IAM group | A collection of IAM users | DBA or Developer group |
| IAM policy | JSON rules that grant or deny permissions | View RDS instances or create snapshots |
| Least privilege | Grant only what is required for the task | A backup operator can create snapshots but not delete databases |

Users can belong to multiple IAM groups. Groups are not identities that you sign in as; a user signs in as their own authorized identity. Applicable group and user policies are evaluated together. Modern workforce access should preferably use IAM Identity Center or federation with temporary credentials rather than create long-term credentials for every employee.

```mermaid
flowchart TD
    A[Alice] --> D[Developer group]
    A --> B[DBA group]
    D --> P1[Policy: view RDS configuration]
    B --> P2[Policy: manage approved backup operations]
    P1 --> E[IAM policy evaluation]
    P2 --> E
    E --> R[RDS API decision]
```

Connection to existing DBA knowledge: an IAM user and group resemble a PostgreSQL login role and group role, and an IAM Allow statement resembles a grant. They are not identical. IAM controls AWS infrastructure API permissions; PostgreSQL roles and privileges control database SQL access. Providing an AWS administrator with RDS management permissions does not automatically grant PostgreSQL `rds_superuser`.

## 3. IAM policy JSON structure

A simple read-only RDS discovery policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds:DescribeDBInstances",
      "Resource": "*"
    }
  ]
}
```

| Element | Meaning |
|---|---|
| Version | IAM policy language version, not the creation date |
| Statement | One or more permission rules |
| Effect | `Allow` or `Deny` only |
| Action | AWS API operations to evaluate |
| Resource | The target resource scope; `*` represents all applicable resources |
| Condition | Optional rules that determine when the statement applies |

Use `Action` arrays when multiple operations share the same effect. Use separate statements or policies for different effects. Avoid duplicate keys, invalid IAM action names and trailing commas.

## 4. Policy evaluation: implicit deny versus explicit deny

| Policy A | Policy B | Result in this isolated example |
|---|---|---|
| Allow | Allow | Allowed |
| Allow | No permission specified | Allowed |
| Allow | Explicit Deny | Explicit deny |
| No permission specified | No permission specified | Implicit deny |

An applicable explicit deny overrides an allow. An implicit deny is not a value we put in a policy; it is the authorization decision when there is no applicable allow. Additional restrictions, including permissions boundaries and applicable organization policies, can affect real authorization outcomes.

### Practice scenario from Day 1

Alice is in the DBA group and Audit group. The DBA group allows deleting an RDS instance; the Audit group explicitly denies the same operation. Alice cannot delete the instance under these policies. If the Audit group only permits viewing RDS and contains no applicable deletion deny, the DBA allow can permit deletion, subject to other applicable restrictions.

```mermaid
flowchart TD
    Q[Alice requests rds:DeleteDBInstance] --> E[Evaluate applicable policies]
    E --> A{Applicable explicit deny?}
    A -->|Yes| D[Explicit deny]
    A -->|No| B{Applicable allow and all other controls permit?}
    B -->|Yes| P[Allowed]
    B -->|No| I[Denied]
```

## 5. IAM roles and temporary credentials

Think of an IAM user as an employee identity and an IAM role as an access badge that an authorized user or service can temporarily assume.

### Production problem: Jenkins needs to create RDS snapshots every night

Storing permanent access keys for an IAM user in Jenkins is technically possible but creates credential exposure and rotation risks. When Jenkins runs on EC2, prefer an appropriately scoped IAM role associated with the instance via an instance profile. AWS CLI and supported SDK credential providers obtain and refresh temporary credentials automatically.

```mermaid
flowchart LR
    J[EC2 running Jenkins] --> I[Instance profile / IAM role]
    I --> T[Temporary credentials]
    T --> R[RDS API]
```

Two different policies are important for roles:

- **Trust policy:** which principal is allowed to assume the role (for example, the EC2 service).
- **Permissions policy:** which actions the assumed role is permitted to perform (for example, viewing RDS instances and creating snapshots).

A role that permits only `rds:DescribeDBInstances` cannot create snapshots. A role with snapshot permissions is not usable by an entity that is not authorized to assume it. Both trust and authorization requirements must be satisfied. The local VMware Jenkins lab is not an EC2 instance; do not assume that an EC2 instance profile is available locally. We will design an appropriate temporary authentication mechanism for that environment later.

## 6. Multi-factor authentication (MFA) and root safety

A password is something you know. An additional factor may be something you possess, such as a security key or authenticator device. MFA provides added protection if the password is stolen.

AWS MFA types discussed:

- Passkeys and FIDO security keys (phishing-resistant; recommended by AWS when available).
- Virtual authenticator apps that generate time-based one-time passwords.
- Hardware TOTP tokens.

**Hands-on result:** The learner enabled MFA for the root account, confirmed use of a separate identity for routine work, and stopped using root for learning exercises. No root access keys or MFA secrets were shared.

Root should be reserved for tasks that specifically require it. Never upload access keys, passwords, session tokens, MFA QR codes, or account-sensitive screenshots to GitHub.

## 7. AWS Console, CloudShell, CLI, SDK and Terraform

| Tool | Purpose |
|---|---|
| AWS Console | Manage AWS resources through a graphical interface |
| AWS CloudShell | Browser-based command line using the current signed-in AWS identity |
| AWS CLI | Execute AWS API operations using commands |
| Boto3 | Python SDK for AWS automation |
| Terraform | Provision and maintain infrastructure as code |

### Initial verification commands

```bash
aws --version
aws sts get-caller-identity
aws rds describe-db-instances \
  --region us-east-1 \
  --output json \
  --query 'DBInstances[].DBInstanceIdentifier'
```

- `aws --version`: checks the CLI installation.
- `aws sts get-caller-identity`: identifies the caller executing AWS API requests (STS is Security Token Service).
- `aws rds describe-db-instances`: retrieves RDS instance information.
- `--region`: chooses the service region.
- `--query`: extracts selected response data with JMESPath.
- `--output`: controls the response display format.

The learner confirmed all three commands succeeded. Exact identity and CLI version outputs were not captured in these notes.

## 8. Hands-on policy simulation

No actual RDS databases or snapshots were created or deleted. We used the IAM Policy Simulator to reason about authorization safely. The policies are isolated lab examples, not production-ready permission configurations.

### Step 1: Create a sample policy file

```bash
cat > rds-readonly-policy.json <<'POLICY'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "rds:DescribeDBInstances",
      "Resource": "*"
    }
  ]
}
POLICY
```

Explanation:

- `cat`: reads and outputs text.
- `>`: redirects output to a file, creating or overwriting it.
- `<<'POLICY'`: accepts literal multi-line input until the line containing only the marker `POLICY`; this is called a here-document.
- Verify with `cat rds-readonly-policy.json`.
- Validate JSON syntax with `python3 -m json.tool rds-readonly-policy.json`. This is JSON syntax validation, not semantic validation of AWS permissions.

### Step 2: Run the policy simulator

```bash
aws iam simulate-custom-policy \
  --policy-input-list "$(cat rds-readonly-policy.json)" \
  --action-names rds:DescribeDBInstances rds:DeleteDBInstance \
  --query 'EvaluationResults[].{Action:EvalActionName,Decision:EvalDecision}' \
  --output table
```

| Command segment | Meaning |
|---|---|
| `aws iam simulate-custom-policy` | Invoke IAM's policy simulation API without performing the simulated operations |
| `--policy-input-list` | Pass one or more policy documents as strings |
| `$(cat rds-readonly-policy.json)` | Command substitution: read file contents into the argument |
| Double quotes | Keep the JSON policy together as a single argument |
| `--action-names` | Specify the AWS API operations to test |
| `EvaluationResults[]` | Process each evaluation result with JMESPath |
| `Action:EvalActionName` | Rename the operation field to Action in the display |
| `Decision:EvalDecision` | Rename the evaluation result field to Decision |
| `--output table` | Render a readable table |
| `\` at the end of a shell line | Continue the command on the next line |

General CLI pattern: `aws <service> <operation> <options>`.

### Step 3: Write the backup policy independently

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["rds:DescribeDBInstances", "rds:CreateDBSnapshot"],
      "Resource": "*"
    }
  ]
}
```

This permits viewing instances and creating snapshots; deletion has no allow in this policy. Note that `rds:CreateDBInstance` creates a DB instance, while `rds:CreateDBSnapshot` creates a snapshot of a DB instance.

### Step 4: Create a separate explicit deny policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": ["rds:DeleteDBInstance"],
      "Resource": "*"
    }
  ]
}
```

Save this in a separate file to avoid overwriting the backup policy. Then create another separate hypothetical copy with `Effect: Allow` for the same deletion action. This third policy is only for simulation; do not attach it to an actual identity.

### Step 5: Evaluate all three policies together

From the lab directory after downloading the companion GitHub-ready folder:

```bash
aws iam simulate-custom-policy \
  --policy-input-list \
  "$(cat policies/rds-backup-policy.json)" \
  "$(cat policies/rds-deny-delete-policy.json)" \
  "$(cat policies/rds-allow-delete-policy.json)" \
  --action-names rds:DescribeDBInstances rds:CreateDBSnapshot rds:DeleteDBInstance \
  --query 'EvaluationResults[].{Action:EvalActionName,Decision:EvalDecision}' \
  --output table
```

The output confirms that explicit deny takes precedence even when another policy allows deletion.

## 9. Learner-verified practical results

The following are transcribed from actual successful CloudShell screenshots shared by the learner, not independently collected raw terminal logs.

| Test | DescribeDBInstances | CreateDBSnapshot | DeleteDBInstance |
|---|---|---|---|
| Read-only policy | allowed | Not tested in the screenshot | implicitDeny |
| Backup + deny-delete | allowed | allowed | explicitDeny |
| Backup + deny-delete + allow-delete | allowed | allowed | explicitDeny |

The learner also independently identified that an ungranted snapshot permission would result in `implicitDeny` and wrote three separate policy documents with the correct effect values.

## 10. Mistake log and troubleshooting

| Mistake or error | Correction and takeaway |
|---|---|
| Called IAM a global region | IAM is a global service. |
| Thought Alice could log in as separate IAM groups | IAM groups are collections; Alice signs in as her identity, and applicable policies combine. |
| Initially expected an Audit group's missing allow to override a DBA Allow | Missing permission is implicit denial, not explicit denial. |
| Preferred permanent Jenkins AWS access keys on EC2 | Prefer an instance role and temporary credentials. |
| Confused `DescribeDBInstances` with a trust policy | It is an action in the permissions policy. Trust controls who assumes a role. |
| `InvalidInput: Policy input list item 1 has invalid content` | The initial `file://` argument did not supply the required policy-string list. Pass `"$(cat file.json)"` for each policy instead. |
| Wrote `Effect: ImplicitDeny` | Only Allow and Deny are valid Effect values. |
| Duplicated Effect and Action fields in one statement | Use an array of actions or separate rules. |
| Wrote `rds:DeleteDBInstances` | Correct action: `rds:DeleteDBInstance`. |
| Used `rds:CreateDBInstance` for snapshots | Correct action: `rds:CreateDBSnapshot`. |
| Added a trailing comma in an array | JSON does not allow a trailing comma. |
| Reused an existing policy filename with `>` | The file would be overwritten. Use separate filenames. |
| Repeated an action in the CLI command | List each tested operation once. |

## 11. Certification and interview revision

**Q1. What is IAM?**  
IAM manages authentication and authorization for AWS resources. I use it to grant least-privilege access with policies and roles while keeping database-level privileges separate.

**Q2. What happens when an IAM user belongs to multiple groups?**  
AWS evaluates applicable identity policies together; an applicable explicit deny overrides an allow. Other applicable controls can restrict access further.

**Q3. How do IAM roles help applications on EC2?**  
An instance profile associates an IAM role with EC2, so AWS tooling can obtain temporary credentials rather than storing permanent keys in the application.

**Q4. What is the difference between a trust and a permissions policy?**  
A trust policy defines who may assume a role. A permissions policy defines which operations the role may perform.

**Q5. How do you troubleshoot an AccessDenied error?**  
First, check `aws sts get-caller-identity`, then verify the AWS action, resource, relevant policy statements, trust policy if assuming a role, and applicable restrictive controls. Use the simulator as a safe diagnostic tool. Do not grant broad administrator permissions as a shortcut.

**Q6. Why use MFA for the root account?**  
Because root has extensive account control. An additional authentication factor helps protect the account if the password is compromised. Root should not be used routinely.

## 12. Best learning resources

- [Stephane Maarek — AWS Certified Solutions Architect Associate (Udemy)](https://www.udemy.com/course/aws-certified-solutions-architect-associate-saa-c03/): IAM & AWS CLI; lectures IAM Introduction: Users, Groups, Policies, IAM Roles for AWS Services, and IAM MFA Overview.
- [AWS IAM: setting up an account](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-account-iam.html)
- [AWS IAM policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [AWS IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- [AWS CLI: simulate-custom-policy](https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-custom-policy.html)
- [IAM roles for applications on EC2](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html)
- [AWS root MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/enable-mfa-for-root.html)

## 13. Competency and next revision

- Level 1 — Definition: complete for IAM user, group, role, policy, MFA and AWS CLI.
- Level 2 — Explain concepts: demonstrated through active recall and scenario answers.
- Level 3 — Implement independently: demonstrated through the successful three-policy simulation and account-security steps; continue practicing independently.
- Level 4 — Troubleshoot and assess trade-offs: in progress; revisit live authorized-permission troubleshooting in future labs.

**Next topic:** AWS Budgets and billing protection before provisioning billable resources.  
**Spaced revision dates:** December 27, December 29, January 2, January 9 and January 25 (adjust to actual learning availability).

*This is personal learning and lab experience, not claimed production experience.*
