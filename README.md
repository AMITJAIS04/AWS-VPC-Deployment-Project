# AWS-VPC-Deployment-Project
# Highly Available Web Application using ELB and ASG  

This project demonstrates the design of a **secure and highly available AWS infrastructure** using a Virtual Private Cloud (VPC).  

- **Servers** are deployed in **private subnets** across two Availability Zones.  
- An **Auto Scaling Group (ASG)** ensures scalability and high availability.  
- An **Application Load Balancer (ALB)** distributes incoming traffic across instances.  
- **NAT Gateways** in each Availability Zone provide internet access for private instances while maintaining resiliency.  
- **Security Groups** protect the infrastructure by controlling inbound and outbound traffic.  

The architecture ensures fault tolerance, scalability, and security for running a production-grade web application.  

## Architecture Diagram  

![AWS Architecture](./images/vpc-infrastructure.png)  
