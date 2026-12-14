# Cloud-Flaws

# CloudFlaws – Level 1: AWS S3 Bucket Discovery

## Objective

The objective of this challenge is to identify the hosting infrastructure of `flaws.cloud` using DNS enumeration and reverse DNS lookup.

This exercise demonstrates how an application hosted on Amazon S3 can be identified through DNS records, IP addresses, and AWS regional website endpoints.

## Understanding the Concept

Amazon S3 (Simple Storage Service) allows users to host static websites directly from S3 buckets.

When an S3 bucket is configured for static website hosting:

- The bucket name must be globally unique within the AWS partition.
- The bucket can serve static website content.
- AWS provides a regional website hosting endpoint.
- A custom domain can point to the S3 website endpoint.

For this challenge, `flaws.cloud` is hosted using Amazon S3.

---

## Step 1: DNS Enumeration Using dig

First, perform a DNS lookup to identify the IP addresses associated with the target domain.

**Command:**

```bash
dig flaws.cloud
```

**Observed Output:**

```text
flaws.cloud. IN A 3.5.78.33
flaws.cloud. IN A 16.15.43.36
flaws.cloud. IN A 52.92.133.75
flaws.cloud. IN A 52.218.181.138
flaws.cloud. IN A 52.92.133.51
flaws.cloud. IN A 52.92.138.139
flaws.cloud. IN A 52.92.147.59
flaws.cloud. IN A 3.5.84.46
```

**Screenshot – DNS Enumeration**

![DNS Enumeration using dig](https://github.com/user-attachments/assets/86eec82d-2262-43eb-9c35-b3606f74dcbc)

**Explanation:**

The `dig` command queries DNS records for the specified domain.

The `A` records return IPv4 addresses associated with `flaws.cloud`.

These IP addresses provide initial information about the infrastructure serving the website.

---

## Step 2: Reverse DNS Lookup Using nslookup

After identifying an IP address, perform a reverse DNS lookup to identify its associated hostname.

**Command:**

```bash
nslookup 52.92.133.75
```

**Observed Output:**

```text
75.133.92.52.in-addr.arpa
name = s3-website-us-west-2.amazonaws.com.
```

**Screenshot – Reverse DNS Lookup**

![Reverse DNS Lookup using nslookup](https://github.com/user-attachments/assets/4a00225d-cece-4af5-84f6-4ad3a5d4cf2f)

**Explanation:**

The `nslookup` command performs a reverse DNS lookup using the IP address.

The returned hostname:

```text
s3-website-us-west-2.amazonaws.com
```

indicates that the IP address is associated with Amazon S3 website infrastructure in the AWS `us-west-2` region (Oregon).

This helps identify the hosting technology and AWS region.

**Important:** Reverse DNS provides an infrastructure clue. It does not independently prove that a particular S3 bucket is publicly accessible.

---

## Step 3: Understanding the AWS S3 Website Endpoint

Amazon S3 provides regional endpoints for static website hosting.

The general endpoint structure is:

```text
http://<bucket-name>.s3-website-<region>.amazonaws.com/
```

Breaking down the endpoint:

| Component | Description |
|---|---|
| `flaws.cloud` | S3 bucket name |
| `s3-website` | S3 static website hosting |
| `us-west-2` | AWS region (Oregon) |
| `amazonaws.com` | AWS domain |

Based on the identified bucket name and AWS region, the corresponding website endpoint is:

```text
http://flaws.cloud.s3-website-us-west-2.amazonaws.com/
```

**Screenshot – AWS S3 Website Endpoint**

![AWS S3 Website Endpoint](https://github.com/user-attachments/assets/450e0865-0894-4434-b584-7862913f0484)

**Explanation:**

The bucket name and AWS region are used to identify the corresponding S3 static website endpoint.

Opening this endpoint allows us to access the website through the AWS-provided hosting address rather than its custom domain.

---

## How Does This Work?

The complete discovery process can be summarized as follows:

```text
Target Domain: flaws.cloud
          |
          v
DNS Enumeration (dig)
          |
          v
Identify IP Addresses
          |
          v
Reverse DNS Lookup (nslookup)
          |
          v
Identify AWS S3 Website Infrastructure
          |
          v
Identify AWS Region: us-west-2
          |
          v
Determine S3 Website Endpoint
          |
          v
flaws.cloud.s3-website-us-west-2.amazonaws.com
```

## Key Takeaways

1. `dig` helps identify DNS records and IP addresses associated with a domain.
2. `nslookup` can perform reverse DNS lookups to identify hostnames associated with IP addresses.
3. AWS S3 website endpoints contain regional information.
4. S3 bucket names are globally unique within an AWS partition.
5. DNS enumeration can help identify cloud hosting infrastructure.
6. Identifying an S3 website endpoint does not automatically mean the bucket has insecure permissions.
7. Bucket permissions must be assessed separately to identify public access or other security misconfigurations.

## Final Result

| Finding | Result |
|---|---|
| Target Domain | `flaws.cloud` |
| Hosting Technology | Amazon S3 Static Website Hosting |
| AWS Region | `us-west-2` (Oregon) |
| Discovery Method | DNS Enumeration and Reverse DNS |
| S3 Website Endpoint | `flaws.cloud.s3-website-us-west-2.amazonaws.com` |

**Final Endpoint:**

[http://flaws.cloud.s3-website-us-west-2.amazonaws.com/](http://flaws.cloud.s3-website-us-west-2.amazonaws.com/)

## Learning Outcome

Successfully identified the AWS S3 website hosting infrastructure and its regional endpoint using DNS enumeration and reverse DNS lookup.

This exercise demonstrates how basic reconnaissance techniques can help security testers identify cloud infrastructure and understand potential cloud misconfigurations.

---
## Level 1 – Exploring Publicly Accessible AWS S3 Bucket Permissions

### Objective
Understand how misconfigured Amazon S3 bucket permissions can allow unauthenticated users to list objects within a bucket.

### Command Used

```bash
aws s3 ls s3://flaws.cloud --no-sign-request
```

### Command Breakdown

| Parameter | Description |
|---|---|
| `aws s3 ls` | Lists the contents of an S3 bucket or directory. |
| `s3://flaws.cloud` | Specifies the target S3 bucket. |
| `--no-sign-request` | Sends the request without AWS credentials or request signing. |

### Why Does This Command Work?

The command works because the target S3 bucket allows public listing through its bucket permissions.

Normally, AWS S3 requires valid AWS credentials to access private buckets. However, if a bucket policy or ACL grants the `s3:ListBucket` permission to the public principal (`*`), unauthenticated users can list the bucket's contents.

By using `--no-sign-request`, the AWS CLI sends an unsigned request. AWS evaluates the bucket's permissions and allows the request if public listing is permitted.

**Key permission involved:**

```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:ListBucket",
  "Resource": "arn:aws:s3:::flaws.cloud"
}
```

*Note: This is an illustrative policy demonstrating the permission, not a verified copy of the target bucket's actual policy.*

### Why Might This Command Not Work?

The command may fail if:

1. **Public Listing Is Disabled:** The bucket does not grant anonymous users `s3:ListBucket`.
2. **Bucket Policy Restrictions:** The bucket policy explicitly denies public access or restricts access to specific principals.
3. **S3 Block Public Access:** Account-level or bucket-level settings prevent public bucket policies or ACLs from granting access.
4. **Incorrect Bucket Name:** The specified bucket does not exist or the name is incorrect.
5. **Permission Restrictions:** The bucket may allow public object downloads through `s3:GetObject` but not public listing through `s3:ListBucket`.

### Important Difference Between S3 Permissions

| Permission | Purpose |
|---|---|
| `s3:ListBucket` | Allows users to list objects inside a bucket. |
| `s3:GetObject` | Allows users to download or read individual objects. |
| `s3:PutObject` | Allows users to upload objects. |
| `s3:DeleteObject` | Allows users to delete objects. |

**Important:** Public bucket listing and public object access are two different permissions. A bucket may prevent listing while still allowing access to objects when their exact keys are known.

### Key Takeaway

The `--no-sign-request` option does not bypass AWS authentication or security controls. It simply tells the AWS CLI not to use credentials or sign the request.

If the bucket explicitly allows the requested action for anonymous users, AWS grants access. Otherwise, the request is denied.

This level demonstrates how overly permissive S3 bucket configurations can expose information to unauthenticated users.

----
### Level 1 – S3 Bucket Enumeration Using Cyberduck

After identifying the `flaws.cloud` S3 bucket, Cyberduck was used to connect anonymously and browse its publicly accessible contents.

**1. Cyberduck – S3 Bucket Enumeration**

The Cyberduck application was configured with Amazon S3 and Anonymous Login enabled. After connecting to the target bucket, its accessible contents were displayed.

![Cyberduck S3 Bucket Listing](https://github.com/user-attachments/assets/65ae02a6-c4c7-4bdb-968c-efd024917277)

**2. Browser – Publicly Accessible S3 Bucket**

The same bucket was also accessed directly through a web browser using its S3 endpoint. The browser displayed the publicly accessible bucket contents, confirming that unauthenticated users could enumerate the available objects.

![Browser S3 Bucket Listing](https://github.com/user-attachments/assets/abaa01fb-cef6-4f42-bf3a-8d50ca6cf8f5)

**Observation:**

The S3 bucket allows unauthenticated users to list its contents. This indicates that public bucket listing permissions are enabled, potentially exposing stored object names and other information to external users.
