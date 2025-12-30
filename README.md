# aws-highly-available-web-architecture
Highly available AWS web application using ALB, EC2 Auto Scaling, and Multi-AZ RDS

🚀 Live Demo
http://project1alb-626974813.us-east-2.elb.amazonaws.com/

# AWS Highly Available Web Architecture

## Overview
This project demonstrates the design and implementation of a highly available, secure, and scalable web application architecture on Amazon Web Services. The solution follows AWS best practices and mirrors real-world production deployments.

The architecture separates public-facing resources from private backend systems, automatically replaces failed components, and scales based on demand.


## Technologies Used
- Amazon VPC (public & private subnets across multiple AZs)
- Application Load Balancer (ALB)
- Amazon EC2
- Auto Scaling Group
- Amazon RDS (MySQL, Multi-AZ)
- AWS IAM (least privilege)
- AWS Systems Manager (Session Manager)
- Amazon CloudWatch



## Architecture Overview
- Internet-facing Application Load Balancer deployed in public subnets
- EC2 instances running in private subnets
- Auto Scaling Group spanning multiple Availability Zones
- Multi-AZ RDS database in private subnets
- NAT Gateway for secure outbound internet access
- Security Groups enforcing tier-to-tier access only



## Request Flow
1. Client sends request to the Application Load Balancer
2. ALB forwards traffic to healthy EC2 instances in the target group
3. EC2 instances process requests and interact with the database
4. RDS handles data persistence with automatic failover
5. Auto Scaling replaces unhealthy instances automatically



## High Availability & Fault Tolerance
- Resources distributed across multiple Availability Zones
- ALB performs health checks and removes unhealthy targets
- Auto Scaling Group automatically launches replacement instances
- Multi-AZ RDS provides automatic database failover



## Security Design
- EC2 instances are not publicly accessible
- Security groups allow:
  - Internet → ALB only
  - ALB → EC2 only
  - EC2 → RDS only
- IAM roles used instead of hardcoded credentials
- EC2 managed securely using AWS Systems Manager (no SSH keys)



## Cost Optimization
- Auto Scaling adjusts capacity based on load
- Private subnets reduce attack surface
- Managed services reduce operational overhead


## What This Project Demonstrates
- AWS networking fundamentals
- High availability design
- Secure cloud architecture
- Auto Scaling and load balancing
- Real-world production patterns



## Possible Enhancements
- HTTPS with ACM
- CI/CD pipeline
- WAF integration
- Serverless frontend


## Author
Built by [Your Name]
