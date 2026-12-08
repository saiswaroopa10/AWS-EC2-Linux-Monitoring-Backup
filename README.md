\# AWS EC2 Linux Server Deployment, Monitoring \& S3 Backup



\## Project Overview



This project demonstrates how to deploy and manage a Linux web server on AWS EC2, monitor server performance using Amazon CloudWatch, configure alerts using Amazon SNS, and back up important files to Amazon S3 with versioning enabled.



It also includes practical Linux administration and troubleshooting exercises.



\## Project Objectives



\- Launch and configure an Amazon EC2 Linux instance.

\- Connect to the server securely using SSH.

\- Install and configure the Apache web server.

\- Host a basic website on EC2.

\- Monitor CPU, memory, disk and network metrics.

\- Configure CloudWatch alarms and SNS email notifications.

\- Collect and monitor Linux and Apache logs.

\- Configure S3 backup and versioning.

\- Practise real-world Linux troubleshooting.



\## AWS Services and Tools Used



| Service / Tool | Purpose |

|---|---|

| Amazon EC2 | Host the Linux server |

| Amazon Linux 2023 | Server operating system |

| Apache HTTP Server | Host the website |

| Amazon CloudWatch | Monitor server metrics |

| CloudWatch Agent | Collect memory, disk and log data |

| CloudWatch Logs | Store and monitor logs |

| Amazon SNS | Send email alerts |

| AWS IAM | Manage permissions and roles |

| Amazon S3 | Store backup files |

| AWS CLI | Interact with AWS services |

| Linux Shell | Server administration |

| Git | Version control |

| GitHub | Project documentation and publishing |



\## Project Architecture



```text

&#x20;                Internet

&#x20;                   |

&#x20;                   |

&#x20;             Amazon EC2

&#x20;            Linux Server

&#x20;                   |

&#x20;            Apache Web Server

&#x20;                   |

&#x20;             Hosted Website

&#x20;                   |

&#x20;         -----------------------

&#x20;         |                     |

&#x20;   CloudWatch Agent         AWS CLI

&#x20;         |                     |

&#x20;         v                     v

&#x20;   CloudWatch Metrics      Amazon S3

&#x20;   CloudWatch Logs         Backup Files

&#x20;         |

&#x20;         v

&#x20;     CPU Alarm

&#x20;         |

&#x20;         v

&#x20;      Amazon SNS

&#x20;         |

&#x20;         v

&#x20;     Email Alert

```



\## Implementation Steps



\### 1. EC2 Instance Setup



\- Launched an EC2 instance using Amazon Linux 2023.

\- Connected to the instance using SSH and a PEM key.

\- Checked Linux system information and resources.

\- Practised commands such as:



```bash

whoami

hostname

pwd

uname -r

cat /etc/os-release

free -h

df -h

```



\### 2. Apache Web Server Deployment



Installed Apache:



```bash

sudo dnf install -y httpd

```



Started the service:



```bash

sudo systemctl start httpd

```



Enabled Apache to start automatically during boot:



```bash

sudo systemctl enable httpd

```



Created a basic website:



```bash

echo "<h1>Welcome to My AWS EC2 Web Server</h1>" | sudo tee /var/www/html/index.html

```



Configured the EC2 Security Group to allow HTTP traffic on port 80.



Verified the website using a browser and:



```bash

curl http://localhost

```



\### 3. CloudWatch Monitoring



Created a CloudWatch dashboard named:



`EC2-Linux-Server-Monitoring`



Configured monitoring for:



\- CPU Utilization

\- Network In

\- Network Out

\- EC2 Status Checks

\- Memory Utilization

\- Disk Utilization



Installed and configured the CloudWatch Agent to collect memory and disk metrics.



\### 4. CloudWatch Alarm and SNS Notifications



Created a CloudWatch alarm named:



`EC2-High-CPU-Alarm`



Configuration:



\- Metric: CPUUtilization

\- Threshold: Greater than 70%

\- Evaluation period: 5 minutes

\- Statistic: Average



Created an SNS topic named:



`EC2-CPU-Alert`



Configured and confirmed an email subscription for notifications.



\### 5. CloudWatch Logs



Configured the CloudWatch Agent to collect:



\- Apache Access Logs

\- Apache Error Logs

\- Linux System Logs



CloudWatch Log Groups:



```text

/aws/ec2/apache/access

/aws/ec2/apache/error

/aws/ec2/linux/system

```



Verified log collection using a test system log message.



\### 6. IAM Role Configuration



Created an EC2 IAM role:



`EC2-CloudWatch-Agent-Role`



Attached permissions for:



\- CloudWatch Agent

\- AWS Systems Manager

\- S3 Backup Operations



Created a custom IAM policy named:



`EC2-S3-Backup-Policy`



Used IAM roles instead of storing AWS access keys directly on the EC2 instance.



\### 7. Amazon S3 Backup and Versioning



Created an S3 bucket:



`sai-ec2-linux-backup-2026`



Configured:



\- Block Public Access

\- Server-side encryption using SSE-S3

\- S3 Versioning

\- Standard storage class



Created a backup file containing Linux server information.



Uploaded the file using:



```bash

aws s3 cp \~/backup/server-info.txt s3://sai-ec2-linux-backup-2026/

```



Downloaded and verified the backup.



Created multiple versions of the file and successfully restored an earlier version using its Version ID.



\## Linux Troubleshooting Scenarios



Practised the following troubleshooting scenarios:



| Scenario | Commands / Tools |

|---|---|

| Apache service failure | systemctl, curl |

| Website permission issue | chmod, ls -l |

| Disk space investigation | df -h, du -sh |

| High CPU usage | top, ps |

| High memory usage | free -h, ps |

| OOM investigation | journalctl |

| Network connectivity | ip addr, ping |

| DNS resolution | ping google.com |



\### Troubleshooting Examples



\*\*Apache service failure\*\*



```bash

sudo systemctl status httpd

sudo systemctl start httpd

curl -I http://localhost

```



\*\*Disk usage investigation\*\*



```bash

df -h

sudo du -sh /var/log

sudo dnf clean all

```



\*\*Memory investigation\*\*



```bash

free -h

ps aux --sort=-%mem | head -10

sudo journalctl -k | grep -i -E 'out of memory|oom|killed process'

```



\*\*Network troubleshooting\*\*



```bash

ip addr

ping -c 4 8.8.8.8

ping -c 4 google.com

```



\## Key Learnings



\- EC2 instance deployment and SSH connectivity.

\- Linux commands and server administration.

\- Apache installation and web hosting.

\- AWS IAM roles and permissions.

\- CloudWatch metrics, dashboards and alarms.

\- CloudWatch Agent configuration and log collection.

\- SNS email notifications.

\- S3 backup, restoration and versioning.

\- Linux CPU, memory, disk and network troubleshooting.

\- AWS CLI operations.



\## Future Improvements



\- Automate backups using scheduled jobs.

\- Configure additional CloudWatch alarms.

\- Explore automated infrastructure deployment using Terraform.

\- Configure automated application deployment.

\- Improve server security and monitoring.



\## Author



\*\*Sai Swaroopa M S\*\*



AWS | Linux | Cloud Computing | DevOps – Learning Projects



