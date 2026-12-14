Campus Notes Board

A cloud-hosted application for uploading, storing, viewing, and downloading PDF study notes. The application uses Flask, Gunicorn, Nginx, Amazon EC2, Amazon RDS, Amazon S3, IAM, and CloudWatch.

1. Overview and Architecture

Architecture

                 User / Browser
                       |
                    HTTP :80
                       |
                 Internet Gateway
                       |
                 Public Subnet
                       |
                 EC2 Instance
                 campus-notes-app
                       |
                    Nginx
                       |
                   Gunicorn
                       |
                 Flask Application
                    /       \
                   /         \
             Amazon RDS    Amazon S3
             (Private)     (Private)
             MySQL         PDF Storage

Main Components

- Amazon VPC: Isolated network for the application.
- Public subnet: Hosts the EC2 application server.
- Private subnets: Used for the RDS database.
- Internet Gateway: Provides internet connectivity to the public subnet.
- EC2: Runs the Campus Notes application.
- Nginx: Acts as the reverse proxy.
- Gunicorn: Runs the Flask application.
- RDS: Stores note metadata.
- S3: Stores uploaded PDF files.
- IAM: Provides controlled access to AWS services.
- CloudWatch: Monitors EC2 CPU utilization.
- CloudTrail: Records AWS API activity.

2. Prerequisites

- An AWS account.
- An IAM identity with the permissions required to create and manage the project resources.
- AWS Region: "eu-north-1" (Europe/Stockholm).
- An EC2 Ubuntu instance.
- Git and GitHub.
- Python and pip.
- An RDS database.
- An S3 bucket.

3. Deployment Steps

3.1 Network Setup

Created a custom VPC named "campus-notes-vpc".

Configured:

- Public subnet.
- Two private subnets.
- Internet Gateway: "campus-notes-igw".
- Public route table: "public-rt".
- Private route table: "private-rt".

The public route table uses the Internet Gateway for external internet access.

3.2 EC2 Setup

Created an EC2 instance named "campus-notes-app".

Application directory:

/opt/campus-notes/app

Python virtual environment:

/opt/campus-notes/venv

Created a dedicated Linux service user named "notes".

3.3 Environment Configuration

The application environment file is:

/etc/notes/notes.env

Restricted its permissions:

chown notes:notes /etc/notes/notes.env
chmod 600 /etc/notes/notes.env

The file is owned by the "notes" user and is not stored in GitHub.

3.4 Gunicorn and systemd

Created a systemd service named "notes.service".

Gunicorn runs the Flask application on:

127.0.0.1:8000

The service runs as the "notes" user and automatically restarts if it stops.

Useful commands:

systemctl status notes
systemctl restart notes
systemctl enable notes

3.5 Nginx Setup

Configured Nginx to listen on port 80 and forward requests to Gunicorn on port 8000.

Configuration file:

/etc/nginx/sites-available/notes

Verification and service commands:

nginx -t
systemctl restart nginx
systemctl status nginx

4. Configuration Variables

The application uses environment variables to separate configuration from source code.

Variable| Meaning
"DB_HOST"| RDS endpoint
"DB_PORT"| Database port
"DB_NAME"| Database name
"DB_USER"| Database username
"DB_PASSWORD"| Database password
"S3_BUCKET"| S3 bucket name
"AWS_REGION"| AWS Region
"MAX_UPLOAD_MB"| Maximum PDF upload size

The environment file is stored outside the application repository:

/etc/notes/notes.env

Permissions: "600".

No real credentials or passwords should be committed to GitHub.

5. Database and S3 Setup

Amazon RDS

Created an RDS database named:

campus-notes-db

The database is placed in private subnets and uses MySQL-compatible connectivity on port "3306".

The application connects to the database through the private network.

Amazon S3

Created the bucket:

campus-notes-storage-2026

PDF objects are stored under:

notes/

The application uses S3 to store uploaded PDF files and retrieve them for downloads.

Direct public access to stored objects is restricted. An unauthenticated direct object URL returns "AccessDenied".

6. Security

Security Groups

app-sg

- Allows HTTP traffic on port "80" from the administrator's current public IP.
- Does not allow inbound SSH access.

db-sg

- Allows MySQL/Aurora traffic on port "3306".
- Source is "app-sg", not the public internet.

IAM Role

EC2 uses the IAM role:

notes-ec2-role

The application obtains AWS credentials through the EC2 instance role instead of storing AWS access keys.

The inline policy "notes-s3-access" grants:

- "s3:PutObject" — upload PDF files.
- "s3:GetObject" — download PDF files.
- "s3:ListBucket" — list objects within the permitted "notes/" prefix.

The policy restricts object access to the project's S3 bucket and notes folder.

Additional Security

- RDS is not publicly accessible.
- S3 objects are not publicly accessible.
- Application environment variables are stored outside Git.
- The Linux application service runs under a dedicated user.
- Security group rules restrict access between application and database tiers.

7. Evidence

Screenshots are stored in the repository's "screenshots/" directory.

Evidence to include:

- [ ] Application running in the browser.
- [ ] EC2 and RDS configuration.
- [ ] Successful PDF upload and download.
- [ ] S3 object stored under "notes/".
- [ ] Direct S3 URL returning "AccessDenied".
- [ ] CloudWatch EC2 CPU alarm in ALARM state.
- [ ] CloudWatch EC2 CPU alarm returning to OK.
- [ ] CloudTrail event details for the Campus Notes EC2 instance.
- [ ] Database security group fault and recovery.
- [ ] S3 permission fault and recovery.
- [ ] Public route fault and recovery.

8. Known Limitations, Cost and Cleanup

Known Limitations

- The application currently uses HTTP rather than HTTPS.
- The HTTP security group rule is restricted to the administrator's current public IP.
- The application health check reports "HeadBucket denied" because the current IAM policy does not grant the additional permission required for that check. PDF uploads and downloads work with the configured object permissions.

Cost Estimate

AWS resources may incur charges depending on usage, instance size, database configuration, storage, and monitoring.

Actual project cost should be checked using AWS Billing and Cost Explorer.

- Estimated project cost: [Add your estimate]
- Actual project cost: [Add actual cost from AWS Billing]

Cleanup

After the project presentation and evaluation:

1. Delete the EC2 instance.
2. Delete the RDS database after taking any required backups.
3. Delete S3 objects and the bucket.
4. Remove unused IAM roles and policies.
5. Delete security groups and networking resources.
6. Delete the VPC after removing its dependent resources.
7. Verify that no unwanted billable resources remain.

Important:  I'll perform  Cleanup after project evaluation and presentation.
