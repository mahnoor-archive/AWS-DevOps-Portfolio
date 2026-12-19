# Production-Style Cloud Deployment on AWS

## Project Overview

This project demonstrates the deployment of a web server on AWS using a custom Virtual Private Cloud (VPC), Amazon EC2, and Apache HTTP Server.

The infrastructure was configured manually in an AWS Academy Learner Lab environment, with EC2 User Data used to automate the web server setup.

## Architecture

The infrastructure includes:

- One custom VPC with CIDR block `10.0.0.0/16`
- Two public subnets across two Availability Zones
- Two private subnets across two Availability Zones
- An Internet Gateway attached to the VPC
- A public route table with a default route to the Internet Gateway
- A Security Group configured to allow HTTP traffic on port 80
- An Amazon EC2 instance running Amazon Linux 2023

## AWS Services & Technologies

| Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Subnets | Network segmentation |
| Internet Gateway | Internet connectivity for public resources |
| Route Tables | Traffic routing |
| Security Groups | Instance-level traffic control |
| Amazon EC2 | Virtual server hosting |
| Amazon Linux 2023 | Operating system |
| Apache HTTP Server | Web server |

## Implementation

1. Created a custom VPC with the CIDR range `10.0.0.0/16`.
2. Configured two public and two private subnets across two Availability Zones.
3. Attached an Internet Gateway to the VPC.
4. Configured the public route table with `0.0.0.0/0` pointing to the Internet Gateway.
5. Created a Security Group allowing inbound HTTP traffic on TCP port 80.
6. Launched an EC2 instance using Amazon Linux 2023.
7. Used EC2 User Data to install Apache, create a custom HTML page, and start the web server.
8. Verified the deployment by accessing the website through the instance's public IP address.

## Deployment Result

The custom webpage was successfully hosted on the EC2 instance using Apache HTTP Server.

## Challenges & Troubleshooting

The initial EC2 deployment encountered a User Data execution issue. After troubleshooting, I launched a second instance with a revised startup script and successfully deployed the website.

## Key Takeaways

- Understanding VPC networking fundamentals.
- Configuring public and private subnets.
- Managing routing and network access.
- Deploying and configuring EC2 instances.
- Automating server setup with EC2 User Data.
- Troubleshooting deployment issues.

## Project Evidence

Screenshots documenting the AWS infrastructure configuration and successful website deployment are included in the `/screenshots` directory.

---

**Environment:** AWS Academy Learner Lab  
**Region:** US West (Oregon) — `us-west-2`
