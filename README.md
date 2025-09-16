<<<<<<< HEAD
# aws-iam-project
This repository contains my AWS IAM Assignment where I practiced identity and access management in AWS.
=======
# AWS IAM Project

## Overview
This project demonstrates the use of **AWS Identity and Access Management (IAM)** by creating users, groups, policies, and roles.  
I also tested access using **AWS CLI** and **CloudShell**, and documented the results with screenshots.  

---

## Repository Contents
- **/screenshots/** → Contains screenshots of tasks  
- **README.md** → Summary of the project  

---

## Getting Started

### Prerequisites
- An **AWS Account** with permissions to create IAM users, groups, roles, and S3 buckets.  
- **AWS CLI** installed on your local machine or VM.  
- An **EC2 instance** with SSH access (key pair).  

### Setup Instructions
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
````

2. Configure AWS CLI with your IAM user credentials:

   ```bash
   aws configure
   ```

   Provide:

   * AWS Access Key ID
   * AWS Secret Access Key
   * Default region name
   * Output format (json)

3. Verify your identity:

   ```bash
   aws sts get-caller-identity
   ```

4. Follow the documented steps in this README to:

   * Create IAM users, groups, and policies
   * Set up S3 buckets
   * Attach IAM roles to EC2 instances
   * Test access via CLI

---

## Tasks Completed

1. Created IAM users and groups
2. Attached managed and custom policies
3. Created IAM roles with trust relationships
4. Tested access via AWS CLI/CloudShell
5. Collected screenshots

---

## Steps I Followed

### 1. IAM User and Group

* Created a new IAM user **StudentUser** with programmatic access.
* Created an IAM group **Developers**.
* Attached the managed policy **AmazonS3ReadOnlyAccess** to the group.
* Added **StudentUser** to the **Developers** group.

### 2. Custom Policy

Wrote a custom IAM policy that:

* Grants **full access** to Amazon S3.
* Grants **read-only access** to Amazon EC2.
* Attached this custom policy to the **Developers** group.

### 3. AWS CLI Setup

* Installed and configured **AWS CLI** on my Ubuntu VM using the Access Key and Secret Key for **StudentUser**.
* Verified setup with:

  ```bash
  aws sts get-caller-identity
  ```

### 4. CLI Hands-On

* Listed available S3 buckets:

  ```bash
  aws s3 ls
  ```
* Created a new S3 bucket:

  ```bash
  aws s3 mb s3://studentuser-assignment-bucket123
  ```
* Tested EC2 read-only permissions:

  ```bash
  aws ec2 describe-instances
  ```

### 5. CloudShell

* Opened **AWS CloudShell** from the console.
* Verified S3 access by running:

  ```bash
  aws s3 ls
  ```

### 6. IAM Role for EC2

* Created a role **EC2S3ReadWriteRole** with **S3 Read/Write permissions**.
* Attached the role to my **EC2 instance**.
* From inside EC2 (via SSH), uploaded a test file to S3:

  ```bash
  aws s3 cp /etc/hostname s3://studentuser-assignment-bucket123/
  ```
* Verified the file was uploaded successfully to the bucket.

---

##  Challenges and Solutions

* **AccessDenied errors in S3** → Solved by including both:

  * `arn:aws:s3:::bucket`
  * `arn:aws:s3:::bucket/*`
    in the IAM policy.

* **Bucket name conflict** → Solved by creating a unique bucket:
  `studentuser-assignment-bucket123`.

* **EC2 AccessDenied to S3** → Fixed by attaching a proper **ReadWrite policy** to the EC2 IAM role.

---

## Responsibility Model (IAM)

### AWS Responsibility – *Security of the Cloud*

* Protecting infrastructure (hardware, networking, data centers).
* Ensuring IAM as a service is available and secure.

### Customer Responsibility – *Security in the Cloud*

* Creating and managing IAM users, groups, roles, and policies.
* Controlling access to resources using **least-privilege principles**.
* Protecting credentials (keys, passwords).
* Monitoring activity with **CloudTrail**.

## Conclusion
This project improved my understanding of IAM, the principle of least privilege, and the shared responsibility model in AWS.
>>>>>>> b7307b1 (Initial commit - AWS-IAM-PROJECT)
