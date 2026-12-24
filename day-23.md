# Day 23 — IAM Home Alone (AWS IAM Enumeration, Role Chaining & Cloud Privilege Escalation)

## Overview
Investigated a locked-down AWS environment from the AWS Console by enumerating IAM users, policies, and trust relationships, 
chaining IAM role assumptions (`Switch Role`) to read objects from an S3 bucket, and invoking a Lambda function (`PowerPlantUnlock`) 
via the console Test feature to restore access.

## Learning Objectives
* Enumerate IAM users, attached policies, and roles within the AWS Console.
* Understand how IAM role assumption (`sts:AssumeRole` / **Switch Role**) works and perform a role switch.
* Browse and read objects inside an Amazon S3 bucket.
* Execute an AWS Lambda function using the console's **Test** workflow.

## Investigation & Escalation Flow
* **IAM Enumeration:** Checked IAM users to confirm baseline accounts lacked direct policies or group memberships, then inspected the 
provided temporary user's policy to locate a scoped `sts:AssumeRole` permission.
* **Trust & Role Inspection:** Verified the target role's permissions and **Trust relationships** tab to confirm the temporary identity 
was authorized to assume it.
* **First Role Switch & S3 Discovery:** Used **Switch Role** with the account ID and role name to pivot into the auditor context, opened the S3 bucket, and inspected objects (including `password.txt` and `ops-access.txt` containing the next operational role name).
* **Second Role Switch & Lambda Execution:** Chained into the operations role via **Switch Role**, opened `PowerPlantUnlock` in AWS 
Lambda, configured and saved a test event, and invoked it to complete the objective.

## Key Takeaways & Methodology
* **Role Chaining Amplifies Blast Radius:** Even when an initial IAM user looks heavily restricted, a single `sts:AssumeRole` permission 
paired with secrets stored in S3 can turn a temporary identity into a multi-hop privilege escalation path.
* **Trust Policies + Identity Policies Must Both Be Audited:** Reviewing attached permissions alone is not enough—defenders must inspect 
role trust relationships, external IDs, and conditions to prevent unintended assumption.
* **Keep Secrets Out of S3 & Enforce Guardrails:** Avoid storing credentials or role instructions in plaintext S3 objects, apply 
least-privilege resource scopes, and monitor `AssumeRole`, S3 `GetObject`, and Lambda `Invoke` events in CloudTrail.
