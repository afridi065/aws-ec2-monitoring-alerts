# AWS EC2 Monitoring & Email Alert System

An EC2 instance runs in a custom VPC. A CloudWatch alarm watches its CPU, and an SNS topic emails me when the alarm changes state.

Region: Asia Pacific (Sydney) ap-southeast-2

## Flow
EC2 -> CloudWatch metric (CPUUtilization) -> CloudWatch alarm -> SNS topic -> email

## Services used
- VPC, public subnet, Internet Gateway, route table (0.0.0.0/0 to IGW)
- EC2 (Amazon Linux 2023, t3.micro)
- Security Group: SSH (22) only from my IP
- IAM role attached to the instance (no access keys on the server)
- CloudWatch alarm: Average CPUUtilization > 70% for 2 x 5-minute periods
- SNS topic ec2-cpu-alerts with an email subscription

## Alarm setup
- Metric: CPUUtilization (AWS/EC2), Average, period 300 s
- 2 of 2 datapoints above 70%, missing data treated as not breaching
- Actions: notify SNS on ALARM and on OK

## Testing
Installed stress-ng and generated CPU load:
    sudo dnf install -y stress-ng
    nohup stress-ng --cpu 2 --timeout 900s > ~/stress.log 2>&1 &

Result: alarm moved INSUFFICIENT_DATA to OK and the email arrived through SNS. ALARM-state screenshots to be added.

## Challenges and learnings
- Public IP changed after a stop/start; an Elastic IP would keep it fixed.
- A load test stops when the SSH session closes, so I run it with nohup.
- Learned how alarm periods and missing-data handling affect alerts.

## Future improvements
- Memory and disk alarms with the CloudWatch Agent
- Lambda auto-remediation
- Auto Scaling Group
- Terraform
